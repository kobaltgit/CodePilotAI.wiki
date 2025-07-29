# Chapter 6: Менеджер Базы Данных (DBManager)


Добро пожаловать в шестую главу нашего руководства по CodePilotAI! В предыдущей главе, [Менеджер GitHub (GitHubManager)](05_менеджер_github__githubmanager__.md), мы узнали, как наше приложение взаимодействует с удаленными репозиториями, чтобы получать файлы для анализа. Но что происходит со всей этой информацией — историей чата, проанализированными данными, вашими настройками — после того, как вы закрываете CodePilotAI? Неужели все теряется?

К счастью, нет! Именно здесь на сцену выходит **Менеджер Базы Данных (`DBManager`)**. Это специальный модуль, который выступает в роли "хранителя памяти" вашего приложения, позволяя сохранять и загружать все ваши рабочие сессии.

## Что такое Менеджер Базы Данных (`DBManager`)?

Представьте, что CodePilotAI — это ваш рабочий стол. Вы раскладываете на нем документы (файлы проекта), записываете заметки (история чата), настраиваете инструменты (параметры ИИ). Когда вы уходите домой, вам нужно собрать все это, чтобы завтра продолжить с того же места.

**Менеджер Базы Данных (`DBManager`)** — это как ваш личный архивариус и "сейф" в одном лице. Его основная задача — упаковывать все данные вашей текущей рабочей сессии в один специальный файл с расширением `.cpai` и, наоборот, распаковывать их оттуда, когда вы хотите вернуться к работе.

Он решает следующие ключевые проблемы:

1.  **Сохранение прогресса:** Позволяет вам закрыть приложение и вернуться к работе в любой момент, не теряя прогресс диалога с ИИ и не переанализируя проект заново.
2.  **Целостность данных:** Все данные, относящиеся к одной сессии (история чата, настройки, проанализированный контекст проекта, такой как саммари и чанки), хранятся вместе, в одном файле.
3.  **Удобство использования:** Вместо множества отдельных файлов или сложных папок, у вас есть один простой файл `.cpai`, который можно легко перемещать или архивировать.

Таким образом, `DBManager` — это компонент, который обеспечивает "память" приложения, позволяя вам бесшовно продолжать работу с того места, где вы остановились.

## Решаем задачу: Сохранение и загрузка сессии

Давайте рассмотрим, как `DBManager` работает, когда вы сохраняете, а затем загружаете свою рабочую сессию.

### Сценарий 1: Сохранение сессии

Предположим, вы проанализировали проект, пообщались с ИИ и теперь хотите сохранить все это, чтобы продолжить завтра.

1.  Вы нажимаете **"Файл -> Сохранить сессию"** в [Главном Окне Приложения (MainWindow)](01_главное_окно_приложения__mainwindow__.md).
2.  `MainWindow` сообщает [Модели Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md), что пользователь хочет сохранить сессию.
3.  `ChatViewModel` передает эту команду в [Модель Чата (ChatModel)](03_модель_чата__chatmodel__.md), вызывая метод `save_session()`.
4.  `ChatModel` собирает все текущие данные: историю чата, проанализированный контекст проекта и все настройки (какая модель ИИ была выбрана, какие расширения анализировались и т.д.).
5.  **`ChatModel` вызывает `db_manager.save_session_data()`, передавая ему все собранные данные.**
6.  `DBManager` открывает (или создает) файл `.cpai` по указанному пути, организует внутри него базу данных SQLite и записывает туда метаданные, сообщения чата и проанализированный контекст.
7.  `DBManager` сообщает `ChatModel` об успехе или неудаче.
8.  `ChatModel` обновляет внутреннее состояние приложения (например, сбрасывает флаг "несохраненные изменения") и информирует `ChatViewModel` / `MainWindow` об успешном сохранении.

Вот как выглядит этот процесс:

```mermaid
sequenceDiagram
    participant P as Пользователь
    participant MW as Главное Окно (MainWindow)
    participant CVM as Модель Представления Чата (ChatViewModel)
    participant CM as Модель Чата (ChatModel)
    participant DBM as Менеджер Базы Данных (DBManager)
    participant CF as Файл .cpai (SQLite)

    P->>MW: Нажимает "Сохранить сессию"
    MW->>CVM: Вызов: saveSession()
    CVM->>CM: Вызов: save_session()
    CM->>CM: 1. Собирает текущие данные сессии (чат, контекст, настройки)
    CM->>DBM: 2. Вызов: save_session_data(путь, метаданные, сообщения, контекст)
    DBM->>CF: 3. Открывает/создает файл .cpai (SQLite DB)
    DBM->>CF: 4. Очищает старые таблицы и записывает новые данные
    CF-->>DBM: (Данные записаны)
    DBM-->>CM: Возврат: True (успех)
    CM->>CM: 5. Обновляет внутренний статус сессии (больше не "грязная")
    CM-->>CVM: Сигнал: sessionSavedSuccessfully()
    CVM-->>MW: Сигнал: sessionSavedSuccessfully() / statusMessageChanged()
    MW->>MW: Отображает сообщение: "Сессия сохранена."
```

### Сценарий 2: Загрузка сессии

Теперь вы хотите открыть ранее сохраненную сессию.

1.  Вы нажимаете **"Файл -> Открыть сессию..."** в [Главном Окне Приложения (MainWindow)](01_главное_окно_приложения__mainwindow__.md) и выбираете `.cpai` файл.
2.  `MainWindow` сообщает [Модели Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md), что пользователь выбрал файл для открытия.
3.  `ChatViewModel` передает эту команду в [Модель Чата (ChatModel)](03_модель_чата__chatmodel__.md), вызывая метод `load_session()`.
4.  **`ChatModel` вызывает `db_manager.load_session_data()`, передавая ему путь к файлу.**
5.  `DBManager` открывает `.cpai` файл, подключается к внутренней SQLite базе данных и считывает метаданные, сообщения чата и контекстные данные.
6.  `DBManager` возвращает считанные данные в `ChatModel`.
7.  `ChatModel` получает эти данные и обновляет все свои внутренние переменные: загружает историю чата, заполняет контекст проекта, применяет сохраненные настройки.
8.  `ChatModel` информирует `ChatViewModel` и `MainWindow` о том, что сессия успешно загружена, и интерфейс должен быть обновлен.
9.  `MainWindow` полностью перестраивает свое отображение, показывая вам ту же самую рабочую среду, которая была при сохранении.

## `DBManager` под капотом (в коде)

`DBManager` (находится в файле `db_manager.py`) использует библиотеку `sqlite3` — встроенную в Python, легкую базу данных, которая хранит все данные в одном файле.

### Структура БД (`DATABASE_SCHEMA`)

Первое, что делает `DBManager`, это определяет, как данные будут организованы внутри `.cpai` файла. Это делается с помощью SQL-схемы.

```python
# --- Из файла: db_manager.py ---
DATABASE_SCHEMA = """
CREATE TABLE IF NOT EXISTS metadata (
    id INTEGER PRIMARY KEY DEFAULT 1,
    project_type TEXT CHECK(project_type IN ('github', 'local')),
    repo_url TEXT,
    repo_branch TEXT,
    local_path TEXT,
    rag_enabled BOOLEAN,
    model_name TEXT,
    max_output_tokens INTEGER,
    extensions TEXT,
    instructions TEXT,
    created_at TIMESTAMP,
    last_saved_at TIMESTAMP
);

CREATE TABLE IF NOT EXISTS messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    role TEXT NOT NULL CHECK(role IN ('user', 'model')),
    content TEXT NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    order_index INTEGER NOT NULL,
    excluded_from_api BOOLEAN NOT NULL DEFAULT 0
);

CREATE TABLE IF NOT EXISTS context_data (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    file_path TEXT NOT NULL,
    type TEXT NOT NULL CHECK(type IN ('summary', 'chunk', 'full_file')),
    chunk_num INTEGER,
    content TEXT NOT NULL,
    UNIQUE(file_path, type, chunk_num)
);

CREATE INDEX IF NOT EXISTS idx_messages_order ON messages (order_index);
CREATE INDEX IF NOT EXISTS idx_context_filepath ON context_data (file_path);
"""
```
**Объяснение:**
*   `metadata`: Эта таблица хранит общие настройки и информацию о сессии (например, тип проекта, URL репозитория, имя модели, включен ли режим RAG, расширения для анализа, системные инструкции и время создания/сохранения). Используется `id INTEGER PRIMARY KEY DEFAULT 1`, чтобы гарантировать, что будет только одна строка с метаданными.
*   `messages`: Здесь хранится вся история вашего чата с ИИ. Каждое сообщение имеет `role` (user/model), `content` (текст сообщения) и `excluded_from_api` (флаг, указывающий, нужно ли исключить это сообщение из контекста для ИИ). `order_index` сохраняет правильный порядок сообщений.
*   `context_data`: Это новая, очень важная таблица, которая хранит проанализированный контекст проекта. Каждая строка — это либо `summary` (краткий обзор файла), либо `chunk` (логический фрагмент кода), либо `full_file` (полное содержимое файла, если RAG отключен). Здесь есть `file_path` (путь к файлу), `type` (тип контента), `chunk_num` (порядковый номер для чанков, если их несколько из одного файла) и `content` (сам текст).

### Инициализация/Создание БД (`init_session_db`)

Этот метод вызывается каждый раз при попытке сохранить или загрузить сессию, чтобы убедиться, что файл `.cpai` существует и имеет правильную структуру.

```python
# --- Из файла: db_manager.py ---
def init_session_db(filepath: str) -> bool:
    """
    Создает или обновляет файл БД сессии и инициализирует таблицы.
    Возвращает True в случае успеха, False при ошибке.
    """
    if not filepath.endswith(SESSION_EXTENSION):
        logger.error(f"Ошибка: Файл должен иметь расширение {SESSION_EXTENSION}, а не '{filepath}'")
        return False
    try:
        logger.info(f"Инициализация/проверка БД сессии: {filepath}")
        dir_name = os.path.dirname(filepath)
        if dir_name: os.makedirs(dir_name, exist_ok=True) # Создает папки, если их нет
        with _get_connection(filepath) as conn:
            if conn:
                conn.executescript(DATABASE_SCHEMA) # Выполняет SQL-схему для создания таблиц
            else: return False
        logger.debug(f"БД сессии успешно инициализирована/проверена.")
        return True
    except Exception as e:
        logger.error(f"Ошибка при инициализации БД {filepath}: {e}")
        return False
```
**Объяснение:** Метод `init_session_db` сначала проверяет расширение файла (обязательно `.cpai`). Затем он гарантирует, что папка для файла существует. Самое главное — он устанавливает соединение с SQLite базой данных (`_get_connection`) и выполняет `DATABASE_SCHEMA`, который создает все необходимые таблицы, если их еще нет. Это гарантирует, что при каждой загрузке/сохранении данных структура БД всегда актуальна.

### Сохранение данных (`save_session_data`)

Этот метод — "записывающая" часть `DBManager`. Он принимает все данные, собранные [Моделью Чата (ChatModel)](03_модель_чата__chatmodel__.md), и сохраняет их в соответствующие таблицы.

```python
# --- Из файла: db_manager.py ---
def save_session_data(
    filepath: str,
    metadata_dict: Dict[str, Any],
    messages_list: List[Dict[str, Any]],
    context_data_list: List[Dict[str, Any]]
) -> bool:
    """
    Сохраняет (перезаписывает) все данные сессии в файл.
    """
    if not init_session_db(filepath): return False # Убеждаемся, что БД готова
    try:
        logger.info(f"Сохранение данных сессии в: {filepath}")
        current_time = datetime.datetime.now()
        metadata_dict["last_saved_at"] = current_time # Обновляем время сохранения
        if not metadata_dict.get("created_at"): metadata_dict["created_at"] = current_time # Устанавливаем время создания, если его нет

        with _get_connection(filepath) as conn:
            if not conn: return False
            cursor = conn.cursor()
            cursor.execute("BEGIN TRANSACTION;") # Начинаем транзакцию для атомарности

            try:
                # 1. Сохранение метаданных (всегда одна строка с id=1)
                cursor.execute(
                    """
                    INSERT OR REPLACE INTO metadata (...) VALUES (1, ...)
                    """,
                    metadata_dict, # Передаем словарь метаданных
                )

                # 2. Очищаем старые сообщения и вставляем новые
                cursor.execute("DELETE FROM messages;")
                messages_to_insert = [
                    (msg.get("role"), (msg.get("parts", [""])[0] if msg.get("parts") else ""),
                     current_time, index, 1 if msg.get("excluded", False) else 0)
                    for index, msg in enumerate(messages_list)
                ]
                cursor.executemany("INSERT INTO messages (...) VALUES (?, ?, ?, ?, ?)", messages_to_insert)

                # 3. Очищаем старый контекст и вставляем новый
                cursor.execute("DELETE FROM context_data;")
                context_to_insert = []
                for item in context_data_list:
                    chunk_num_val = item.get("chunk_num")
                    if chunk_num_val is None or not isinstance(chunk_num_val, int): chunk_num_val = 0
                    context_to_insert.append((item.get("file_path"), item.get("type"), chunk_num_val, item.get("content")))
                if context_to_insert: cursor.executemany("INSERT INTO context_data (...) VALUES (?, ?, ?, ?)", context_to_insert)

                conn.commit() # Подтверждаем все изменения
                logger.info(f"Сессия успешно сохранена.")
                return True
            except Exception as e:
                logger.error(f"Ошибка во время транзакции сохранения сессии, откат: {e}", exc_info=True)
                conn.rollback() # Откатываем изменения при ошибке
                return False
    except Exception as e:
        logger.error(f"Неожиданная ошибка при сохранении сессии {filepath}: {e}", exc_info=True)
        return False
```
**Объяснение:**
1.  Сначала вызывается `init_session_db`, чтобы гарантировать, что БД готова.
2.  Затем обновляются временные метки в метаданных.
3.  Открывается соединение и начинается **транзакция** (`BEGIN TRANSACTION`). Это очень важно: если в процессе сохранения произойдет ошибка, все изменения будут "откачены" (`conn.rollback()`), и база данных останется в исходном, непротиворечивом состоянии.
4.  Для каждой таблицы (метаданные, сообщения, контекст) сначала удаляются все старые данные (`DELETE FROM ...`), а затем вставляются новые (`INSERT OR REPLACE` для метаданных, `executemany` для сообщений и контекста). `executemany` оптимизирует вставку большого количества строк.
5.  Если все операции прошли успешно, транзакция фиксируется (`conn.commit()`), и изменения становятся постоянными.

### Загрузка данных (`load_session_data`)

Этот метод — "читающая" часть `DBManager`. Он извлекает все данные из файла `.cpai` и возвращает их в структурированном виде.

```python
# --- Из файла: db_manager.py ---
def load_session_data(
    filepath: str,
) -> Optional[Tuple[Dict[str, Any], List[Dict[str, Any]], List[Dict[str, Any]]]]:
    """
    Загружает метаданные, сообщения и контекст из файла сессии.
    Возвращает кортеж (metadata, messages, context_data) или None при ошибке.
    """
    if not os.path.exists(filepath):
        logger.error(f"Файл сессии не найден: {filepath}"); return None
    if not init_session_db(filepath): # Убеждаемся, что БД имеет актуальную схему
        logger.error(f"Не удалось инициализировать/обновить файл сессии '{filepath}' перед загрузкой."); return None
    try:
        logger.info(f"Загрузка данных сессии из: {filepath}")
        with _get_connection(filepath) as conn:
            if not conn: return None

            # 1. Загрузка метаданных
            metadata_cursor = conn.execute("SELECT * FROM metadata WHERE id = 1")
            metadata = metadata_cursor.fetchone() or {}

            # 2. Загрузка сообщений
            messages_cursor = conn.execute("SELECT role, content, excluded_from_api FROM messages ORDER BY order_index ASC")
            messages_list = [
                {"role": row["role"], "parts": [row["content"]], "excluded": bool(row.get("excluded_from_api", False))}
                for row in messages_cursor.fetchall()
            ]

            # 3. Загрузка контекстных данных
            context_cursor = conn.execute("SELECT file_path, type, chunk_num, content FROM context_data ORDER BY file_path, chunk_num ASC")
            context_data_list = []
            for row in context_cursor.fetchall():
                item = dict(row)
                if 'chunk_num' in item and item['chunk_num'] is not None:
                    try: item['chunk_num'] = int(item['chunk_num'])
                    except (ValueError, TypeError): item['chunk_num'] = 0
                context_data_list.append(item)

        logger.info(f"Сессия загружена.")
        return metadata, messages_list, context_data_list
    except Exception as e:
        logger.error(f"Ошибка при загрузке сессии {filepath}: {e}", exc_info=True)
        return None
```
**Объяснение:**
1.  Метод сначала проверяет, существует ли файл и успешно ли инициализирована его структура.
2.  Затем он открывает соединение с БД.
3.  Он выполняет три отдельных SQL-запроса `SELECT` для извлечения данных из каждой таблицы: `metadata`, `messages` и `context_data`.
4.  С помощью `conn.row_factory = dict_factory` (установленного в `_get_connection`) каждая строка, полученная из БД, автоматически преобразуется в словарь Python, что очень удобно.
5.  Извлеченные данные (словари и списки) возвращаются в [Модель Чата (ChatModel)](03_модель_чата__chatmodel__.md), которая затем использует их для восстановления состояния приложения.

## Заключение

В этой главе мы подробно рассмотрели **Менеджер Базы Данных (`DBManager`)** — незаменимый модуль, который дает CodePilotAI "память". Мы узнали, как он использует легковесную базу данных SQLite для сохранения всех аспектов вашей рабочей сессии (истории чата, настроек, проанализированных данных) в один удобный файл `.cpai`, а также как он загружает эти данные, чтобы вы могли продолжить работу без потерь.

`DBManager` является ключевым фактором, обеспечивающим удобство и эффективность использования CodePilotAI, избавляя вас от необходимости каждый раз начинать работу с нуля.

В следующей главе мы рассмотрим **Окно Просмотра Логов (`LogViewerWindow`)**, которое предоставляет ценную информацию для отладки и понимания внутренних процессов приложения.

[Следующая глава: Окно Просмотра Логов (LogViewerWindow)](07_окно_просмотра_логов__logviewerwindow__.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)