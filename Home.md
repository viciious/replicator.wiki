# replicator

## Назначение

Демон онлайн-репликации данных из MySQL в Tarantool 1.5. Каждой таблице на сервере БД можно сопоставить space в Tarantool, выбрав отдельные колонки в сохраняемый кортеж. https://github.com/viciious/replicator

Использует libslave (https://github.com/vozbu/libslave) для подключения к MySQL серверу в качестве slave. Поддерживается только row-based репликация.

Для взаимодействия с Tarantool используется tarantool-c (https://github.com/tarantool/tarantool-c).

Для обмена данных между потоками - ZeroMQ (http://zeromq.org/).

Формат файла конфигурации - libconfig ([формат](http://www.hyperrealm.com/libconfig/test.cfg.txt)).

## Общая схема работы

При запуске демон пытается подключиться к MySql master-серверу в основном потоке и запускает отдельный поток работы с Tarantool. При успешном подключении считывается позицию бинлога в специальном кортеже в Tarantool, и в основном потоке начинает отсчёт бинлога с полученной позиции.

Для таблиц, у которых в конфиге задано соответствие MySQL -> Tarantool space, события INSERT/DELETE/UPDATE транслируются в соответствующие запросы IPROTO. Запросы INSERT и UPDATE транслируются в IPROTO INSERT. Строковые данные из исходного charset'а в таблицах перекодируются в UTF8.

Хранимая в Tarantool позиция бинлога обновляется раз в секунду.

Если позиция бинлога не считывается после подключения к Tarantool, демон считает, что данные в хранилище отсутствуют. В этом случае производится SELECT * для все интересующих таблиц, результаты транслируются в IPROTO INSERT.

Запросы к Tarantool буферизуются по 8кб на уровне пакетов. Буфер пишется в сокет по достижении указанного размера, а также дополнительно каждую секунду. Ошибки выполнения запросов на Tarantool записываются в log-файл.

Дополнительно Tarantool пингуется каждые 5 секунд.

Пользователю, под которым будет ходить replicatord, потребуются права доступа REPLICATION SLAVE и REPLICATION CLIENT, а также SELECT на те таблицы, которые он будет обрабатывать (на те, которые будут в бинлогах, но которые он будет пропускать, SELECT не нужен).

## Обработка ошибок

При потере соединения с Tarantool чтение бинлогов приостанавливается, и демон переходит в режим ожидания. При восстановлении подключения цикл работы возобновляется как при обычном старте.

В случае, если чтение бинлогов невозможно (неверная позиция, отсутствует файл на master), выбрасывается исключение, и демон завершает работу (сообщение "E Teminating").

При потере соединения с master-сервер'ом производится автоматическое переподключение.

## Мониторинг

Состояние процесса можно отслеживать по pid-файлу и логам. Дополнительно отставание от master-сервера раз в 60 секунд отправляется в UDP-пакетах на сервер Graphite:

    seconds_behind_master - мгновенное значение отставания от master в секундах;
    max_seconds_behind_master - максимальное значение отставания от master за последние 60 секунд.

Формат названия графиков: <prefix><hostname>.replicatord.<name>, например: prefix.hive14.replicatord.seconds_behind_master.

По SIGHUP производится переоткрытие log-файла. Конфигурационный файл не перечитывается.

## Проблемы и особенности

~ все integer-поля считаются unsigned;

~ размер исходящего пакета в Tarantool ограничен 10кб;

~ при репликации значения из колонок типа text не переводятся в UTF8;

~ при первоначальном дампе данных гарантированно поддерживаются только поля типов char, varchar, *text, blob, *int, date;

~ репликация работает для таблиц MyISAM и InnoDB, но позиция бинлога запоминается по границам транзакций InnoDB (XID_EVENT). Таким образом, демон при рестарте не окажется в середине транзакции или запроса вида DELETE FROM <table> WHERE 1;

~ при первоначальном дампе данных делается SELECT *, а не только те поля, что предназначены для записи в Tarantool;

~ после потери соединения с Tarantool и переподключения, первое время могут выполняться binlog-команды в очереди ZeroMQ,  скопившиеся от предыдущего коннекта;

~ числа типа float сохраняются в виде uint32, побитово совпадающих с x86fp-представлением исходных данных;

~ числа типа double перед записью в Tarantool приводятся к float;

~ механизм вычисления seconds behind master подразумевает, что на master и slave установлено одинаковое время;

~ для добавления новых таблиц в Tarantool-репликацию необходимо:

    ~ остановить демон

    ~ удалить кортеж с позицией бинлога из Tarantool или изменить значение binlog_pos_key в конфигурации (например, увеличив значение на 1)

    ~ запустить демон, при этом после запуска будет произведён полный дамп всех таблиц, а не только добавленной.

~ подразумевается, что space для хранения позиции бинлога имеет следующую конфигурацию в Tarantool (вместо xx подставить значение конфигурационного параметра binlog_pos_space):  

    ```
    space[xx].enabled = 1
    space[xx].index[0].type = "HASH"
    space[xx].index[0].unique = 1
    space[xx].index[0].key_field[0].fieldno = 0
    space[xx].index[0].key_field[0].type = "NUM"
    ```

## Параметры запуска

```
-c <config_filename>, по умолчанию: /usr/local/etc/replicatord.cfg
-i <pid_filename>, по умолчанию: /var/run/replicatord.pid
-l <log_filename>, по умолчанию: /var/log/replicatord.log
-p - вывести в stdout параметры запуска и выйти
```

## Параметры конфигурации

Если у параметра нет значения по умолчанию, то он является обязательным. Секция graphite является полностью необязательной.

### Секция mysql

| имя | значение по умолчанию |	описание |
|-----|-------------|-------------|
| host | - | |
| port | 3306 | |
| user | - | |
| password | - | |
| connect_retry | 15 | таймаут переподключения при потере TCP-соединения |
| watchdog_timeout | 60 | интервал времени после получения watchdog-потоком пинга от основного потока, когда процесс убивается SIGKILL'ом |

### Секция tarantool

| имя | значение по умолчанию |	описание |
|-----|-------------|-------------|
| host | - | |
| port | 33013 | |
| connect_retry | 15 | Таймаут переподключения при потере TCP-соединения |
| sync_retry | 1000 | Кол-во миллисекунд между попытками сохранить позицию бинлога в Tarantool |
| binlog_pos_space | - | идентификатор Tarantool space для хранения позиции бинлога |
| binlog_pos_key | - | уникальный числовой идентификатор записи в binlog_pos_space для хранения позиции бинлога |
| disconnect_on_error | FALSE | если TRUE, то при получении сообщения об ошибке от Tarantool, соединение с ним будет закрыто | 

### Секция graphite

| имя | значение по умолчанию |	описание |
|-----|-------------|-------------|
| host | graphite.i | |	
| port | 2003 | |
| prefix | prefix. | Префикс графиков Graphite |

### Секция mappings

| имя | значение по умолчанию |	описание |
|-----|-------------|-------------|
| database | - | имя БД в MySQL |
| table | - | имя таблицы в MySQL; в паре с именем БД образует пару, которой сопоставляется space в Tarantool |
| colums | - | список колонок, образующих кортеж, далее сохраняемый в Tarantool |
| space | - | числовой идентификатор Tarantool space |
| key_fields | - | список полей (индексы) в кортеже, образующих уникальный ключ; используется для запросов DELETE |
| insert_call | - | имя встроенной lua-процедуры Tarantool, которую следует вызывать при INSERT-запросе; элеметы кортежа передаются как аргументы. |
| update_call | - | аналогично insert_call, но для UPDATE-запросов. Передабтся только "новые" значения кортежа. |
| delete_call | - | аналогично insert_call, но для DELETE-запросов. Передаются только ключевые поля. |
| simple_filter| - | позволяет фильтровать строки по значениям определённого поля. Поддерживаются только числовые поля. Возможна фильтрация как по положительному критерию, так и по отрицательному. |

## Примеры

### Пример конфигурации

```
mysql = {
    host = "localhost";
    user = "root";
    password = "";
};

tarantool = {
    host = "localhost";
    binlog_pos_space = 0;
    binlog_pos_key = 5;
    disconnect_on_error = FALSE;
}

graphite = {
    host = "graphite.i";
    port = 2003;
    prefix = "prefix.";
}

mappings = (
    {
        database = "db";
        table = "table";
        columns = ( "ID", "Time", "Code", "Flag", "Location" );
        space = 1;
        key_fields = [ 0 ];
    },

    {
        database = "db";
        table = "stat";
        columns = ( "ID", "Flag", "Date", "Cnt", "Grp" );
        space = 3;
        key_fields = [ 0, 1, 2 ];

        insert_call = "insert_stat";
        update_call = "update_stat";
        delete_call = "delete_stat";

        simple_filter : {
            negate = TRUE;
            column = "Slot";
            values = [ 2406L, 5634L ];
        };
    }
)
```

### Пример Lua callbacks

```
-- mysqldate2time converts mysql binlog date to Lua time object
function mysqldate2time(date)
    if date == 0 then
        return 0
    end
    local year = date / 512
    local mon = (date / 32) % 16
    local mday = date % 32
    local time = os.time{year=year, month=mon, day=mday, hour=0}
    return time
end

function insert_link_real(ID, Date, Code, Flag, Location, banner_url_id)
end

function insert_link(ID, Date, Code, Flag, Location, banner_url_id)
	insert_link_real(
		box.unpack('i', ID),
		mysqldate2time(box.unpack('i', Date)),
		box.unpack('i', Code),
		box.unpack('i', Flag),
		box.unpack('i', Location),
		box.unpack('i', banner_url_id)
	)
end
```

## Сборка

Для сборки необходим cmake версии не ниже 2.8.

```
git clone https://github.com/viciious/replicator.git
cd replicator
cmake .
make
```
