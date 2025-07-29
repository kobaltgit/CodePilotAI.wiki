# Chapter 4: Анализатор Проекта (SummarizerWorker)


Добро пожаловать в четвертую главу нашего путешествия по CodePilotAI! В предыдущей главе, [Модель Чата (ChatModel)](03_модель_чата__chatmodel__.md), мы узнали, что `ChatModel` — это "сердце" нашего приложения, управляющее всей логикой взаимодействия с ИИ и данными проекта. Мы также кратко упомянули, что именно `ChatModel` координирует **анализ проекта**, поручая эту сложную задачу специальному "рабочему", чтобы интерфейс не зависал.

В этой главе мы сосредоточимся на этом "рабочем" — **Анализаторе Проекта (`SummarizerWorker`)**. Это ваш невидимый помощник, который глубоко "читает" ваш код, чтобы ИИ мог давать умные и точные ответы.

## Что такое Анализатор Проекта (`SummarizerWorker`)?

Представьте, что вы приходите в библиотеку с огромным количеством книг (файлов вашего проекта), и вам нужно быстро найти информацию по конкретной теме. Самостоятельно перечитывать каждую книгу — это долго и неэффективно.

**Анализатор Проекта (`SummarizerWorker`)** — это как ваш личный библиотекарь, который умеет очень быстро:
1.  **Прочитать каждую книгу (файл)**: Он открывает каждый файл проекта, будь то текстовый файл, код, документ или PDF.
2.  **Написать краткое содержание для каждой книги**: Для каждой книги он создает короткий, но содержательный "конспект" (саммари), используя силу ИИ.
3.  **Разделить код на "смысловые абзацы"**: Если это книга с кодом, он не просто разбивает её на случайные страницы, а выделяет "смысловые абзацы" — отдельные функции, классы, методы. Это достигается с помощью технологии `Tree-sitter`, которая понимает структуру кода.

**Проблема, которую решает `SummarizerWorker`**: Языковые модели ИИ (как Google Gemini) имеют ограничение на количество текста (токенов), которое они могут "прочитать" за один раз. Передавать им весь проект целиком обычно невозможно и неэффективно. `SummarizerWorker` решает эту проблему, предоставляя ИИ только **самую важную и релевантную информацию** — краткие саммари файлов и логически структурированные фрагменты кода. Это позволяет ИИ лучше "понимать" ваш проект и давать более точные и полезные ответы, при этом экономя ваши токены.

## Как это работает на практике? (Использование)

Как пользователь, вы не взаимодействуете с `SummarizerWorker` напрямую. Он запускается автоматически, когда вы нажимаете кнопку **"Анализировать"** в [Главном Окне Приложения (MainWindow)](01_главное_окно_приложения__mainwindow__.md).

**Центральный сценарий**: Вы хотите спросить ИИ: "Объясни, как работает функция `_init_ui` в файле `main.py`?".
Чтобы ИИ мог ответить на этот вопрос, ему нужен контекст. Вот тут и вступает в игру `SummarizerWorker`:

1.  Вы выбираете папку с проектом или репозиторий GitHub.
2.  Нажимаете кнопку "Анализировать".
3.  `MainWindow` передает команду в [Модель Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md).
4.  `ChatViewModel` передает команду в [Модель Чата (ChatModel)](03_модель_чата__chatmodel__.md).
5.  **`ChatModel` запускает `SummarizerWorker` в отдельном потоке**.
6.  `SummarizerWorker` начинает свою работу:
    *   Читает `main.py`.
    *   Создает его краткое саммари (например: "Файл `main.py` содержит основной класс `MainWindow`, который отвечает за пользовательский интерфейс приложения. Он инициализирует UI-элементы и связывает их с логикой ViewModel...").
    *   Разбивает `main.py` на логические чанки, включая отдельный чанк для функции `_init_ui`.
    *   Отправляет эти саммари и чанки обратно в `ChatModel`.
7.  Когда вы зададите свой вопрос, `ChatModel` возьмет нужные саммари и чанки (в том числе про `_init_ui`) и отправит их вместе с вашим вопросом в Gemini API.
8.  ИИ получит точный контекст и сможет дать релевантный ответ.

## Ключевые компоненты `SummarizerWorker`

`SummarizerWorker` выполняет свою работу в несколько этапов:

1.  **Чтение файлов (`_read_file_content`)**: Умеет читать файлы разных форматов (текстовые, DOCX, PDF) как с локального диска, так и из GitHub-репозитория.
2.  **Создание саммари (`_create_summary`)**: Использует Google Gemini API для генерации краткого обзора каждого файла. Это "ИИ-часть" его работы.
3.  **Разбиение кода на чанки (`_split_into_chunks`)**:
    *   **Tree-sitter**: Основной "интеллектуальный" инструмент. Он строит синтаксическое дерево кода (подобно тому, как мозг программиста разбирает код на логические блоки) и затем извлекает отдельные функции, классы, методы. Это позволяет ИИ видеть код в структурированном виде.
    *   **Рекурсивный сплиттер (`RecursiveCharacterSplitter`)**: Если файл не является кодом, или его язык не поддерживается Tree-sitter (например, обычный текстовый документ, JSON или YAML), используется более простой "запасной" метод, который разбивает текст на части по общим правилам (например, по абзацам или строкам).

## `SummarizerWorker` под капотом (в коде)

`SummarizerWorker` — это отдельный поток (`QThread`), что позволяет ему выполнять длительные операции анализа, не блокируя основной интерфейс приложения.

Вот упрощенная схема работы `SummarizerWorker` в процессе анализа проекта:

```mermaid
sequenceDiagram
    participant CM as Модель Чата (ChatModel)
    participant SW as Анализатор Проекта (SummarizerWorker)
    participant FS as Файловая Система/GitHub
    participant LLM as Языковая Модель (Gemini API)
    participant TS as Tree-sitter Splitter
    participant RCS as Рекурсивный Сплиттер

    CM->>SW: Запуск анализа (start())
    SW->>SW: Инициализация (модели, сплиттеры)
    loop Для каждого файла в списке
        SW->>SW: Emit: progress_updated (обновление прогресса)
        SW->>FS: Чтение файла (например, main.py)
        FS-->>SW: Контент файла
        alt Если включен RAG
            SW->>LLM: Запрос саммари для файла
            LLM-->>SW: Саммари текста
            SW->>SW: Emit: file_summarized (обновление UI)
            SW->>SW: Выбор сплиттера (_split_into_chunks)
            alt Если код и поддерживается Tree-sitter
                SW->>TS: Разбиение кода на чанки
                TS-->>SW: Список чанков
            else Иначе (не код/не поддерживается)
                SW->>RCS: Разбиение текста на чанки
                RCS-->>SW: Список чанков
            end
            SW->>CM: Emit: context_data_ready (саммари + чанки)
        else Если RAG отключен
            SW->>CM: Emit: context_data_ready (полный файл)
        end
    end
    SW->>SW: Emit: finished (анализ завершен)
    SW-->>CM: Сигнал: analysisFinished
```

### Инициализация `SummarizerWorker`

При создании `SummarizerWorker` ему передаются все необходимые данные для работы: список файлов, API-ключи, настройки режима RAG (чтобы он знал, нужно ли делать саммари и чанки), а также ссылки на другие компоненты, если он работает с GitHub. Он также инициализирует оба типа сплиттеров.

```python
# --- Из файла: summarizer.py ---
class SummarizerWorker(QThread):
    # ... (объявления сигналов) ...

    def __init__(self,
                 file_paths: List[str],
                 # ... (другие параметры) ...
                 rag_enabled: bool,        # Включен ли режим RAG (интеллектуальный анализ)?
                 gemini_api_key: str,      # Ключ Gemini для саммаризации
                 model_name: str,          # Модель ИИ для саммаризации
                 app_lang: str = 'en'):
        super().__init__()
        self.file_paths = file_paths
        self.rag_enabled = rag_enabled
        self.gemini_api_key = gemini_api_key
        self.model_name = model_name
        self._is_cancelled = False
        self.generative_model: Optional[genai.GenerativeModel] = None

        self.ts_splitter: Optional[TreeSitterSplitter] = None
        self.fallback_splitter = RecursiveCharacterSplitter(chunk_size=1000, chunk_overlap=150)
        
        # Выбираем шаблон промпта для саммаризации в зависимости от языка
        self.summarization_prompt_template = SUMMARIZATION_PROMPT_RU if app_lang == 'ru' else SUMMARIZATION_PROMPT_EN
        
        self._initialize_tree_sitter() # Попытка инициализации Tree-sitter
```
**Объяснение:** В конструкторе `SummarizerWorker` мы видим, что он принимает список путей к файлам для обработки (`file_paths`), а также информацию о том, включен ли режим RAG (`rag_enabled`). Важно, что здесь же создаются экземпляры двух сплиттеров: `TreeSitterSplitter` (для умного разделения кода) и `RecursiveCharacterSplitter` (для обычного текста или как запасной вариант). Метод `_initialize_tree_sitter` пытается загрузить необходимые грамматики для `TreeSitterSplitter`.

### Основной цикл работы: `run`

Метод `run` — это сердце `SummarizerWorker`. Он выполняется в отдельном потоке и отвечает за последовательную обработку всех файлов.

```python
# --- Из файла: summarizer.py ---
class SummarizerWorker(QThread):
    # ...

    @Slot()
    def run(self):
        """Основной метод потока, выполняющий чтение и анализ файлов."""
        logger.info(self.tr("Запуск потока анализа для {0} файлов. Режим RAG: {1}").format(len(self.file_paths), self.rag_enabled))

        try:
            if self.rag_enabled:
                if self._is_cancelled: return
                # Если RAG включен, инициализируем модель Gemini
                try:
                    genai.configure(api_key=self.gemini_api_key)
                    self.generative_model = genai.GenerativeModel(self.model_name)
                except Exception as e:
                    self.error_occurred.emit(self.tr("Ошибка инициализации модели Gemini: {0}").format(e)); return
            
            total_count = len(self.file_paths)
            for i, file_path in enumerate(self.file_paths):
                if self._is_cancelled: break # Проверка отмены

                self.progress_updated.emit(i, total_count, os.path.basename(file_path)) # Обновление прогресса
                content, read_error = self._read_file_content(file_path) # Чтение файла

                if self._is_cancelled: break
                if read_error:
                    self.error_occurred.emit(read_error); continue
                if content is None: continue

                # Если RAG включен, делаем саммари и чанки
                if self.rag_enabled:
                    summary_text = self._create_summary(file_path, content) # Создание саммари с ИИ
                    if self._is_cancelled: break
                    self.file_summarized.emit(file_path, summary_text) # Отправляем саммари для отображения в UI
                    
                    chunks = self._split_into_chunks(file_path, content) # Разбиение на чанки
                    
                    context_for_this_file = []
                    context_for_this_file.append({'file_path': file_path, 'type': 'summary', 'content': summary_text})
                    for j, chunk_text in enumerate(chunks):
                        context_for_this_file.append({'file_path': file_path, 'type': 'chunk', 'chunk_num': j + 1, 'content': chunk_text})
                else: # Если RAG отключен, просто используем полный файл
                    context_for_this_file = [{'file_path': file_path, 'type': 'full_file', 'content': content}]
                    self.file_summarized.emit(file_path, self.tr("(Режим RAG отключен, файл используется целиком)"))

                if context_for_this_file: self.context_data_ready.emit(context_for_this_file) # Отправляем данные в ChatModel

            if self._is_cancelled:
                logger.warning(self.tr("Операция анализа была отменена пользователем."))
            else:
                self.progress_updated.emit(total_count, total_count, self.tr("Завершено"))
        
        finally:
            logger.info(self.tr("Поток анализа завершил свою работу."))
            self.finished.emit() # Сигнал о завершении
```
**Объяснение:** Метод `run` итерируется по всем файлам, переданным при инициализации. Для каждого файла он:
1.  **Обновляет прогресс** и имя текущего файла, сообщая об этом [Модели Чата (ChatModel)](03_модель_чата__chatmodel__.md) через сигнал `progress_updated`.
2.  **Читает содержимое файла** с помощью `_read_file_content`.
3.  **Если режим RAG включен**:
    *   Создает **саммари** файла с помощью `_create_summary` (который, в свою очередь, обращается к Gemini API).
    *   Разбивает содержимое файла на **логические чанки** с помощью `_split_into_chunks`.
    *   Отправляет и саммари, и чанки в `ChatModel` через сигнал `context_data_ready`.
4.  **Если режим RAG отключен**:
    *   Отправляет **полное содержимое** файла в `ChatModel`.
На протяжении всего процесса `run` регулярно проверяет флаг `_is_cancelled`, чтобы операцию можно было прервать по запросу пользователя.

### Чтение содержимого файла: `_read_file_content`

Этот метод отвечает за получение содержимого файла, будь то с локального диска или из GitHub. Он также умеет работать с различными форматами.

```python
# --- Из файла: summarizer.py ---
class SummarizerWorker(QThread):
    # ...

    def _read_file_content(self, file_path: str) -> Tuple[Optional[str], Optional[str]]:
        """Читает контент файла из локального хранилища или GitHub."""
        try:
            from io import BytesIO
            content_bytes = None
            if self.project_type == 'local':
                with open(file_path, 'rb') as f: # Открываем локальный файл
                    content_bytes = f.read()
            elif self.project_type == 'github':
                # Используем GitHubManager для получения файла из репозитория
                content_bytes = self.github_manager.get_file_content(self.repo_object, file_path, self.repo_branch)

            if content_bytes is None: return None, None # Не смогли прочитать

            file_ext = os.path.splitext(file_path.lower())[1]
            if file_ext == '.docx': # Если это DOCX
                if docx is None: return None, self.tr("Пропущен DOCX (библиотека не установлена): {0}").format(os.path.basename(file_path))
                doc = docx.Document(BytesIO(content_bytes))
                return '\n'.join([p.text for p in doc.paragraphs]), None
            elif file_ext == '.pdf': # Если это PDF
                if PdfReader is None: return None, self.tr("Пропущен PDF (библиотека не установлена): {0}").format(os.path.basename(file_path))
                reader = PdfReader(BytesIO(content_bytes))
                if reader.is_encrypted: return None, self.tr("Пропущен зашифрованный PDF: {0}").format(os.path.basename(file_path))
                return '\n'.join([p.extract_text() or "" for p in reader.pages]), None
            else: # Обычный текстовый файл
                return content_bytes.decode('utf-8', errors='ignore'), None
        except Exception as e:
            return None, self.tr("Ошибка чтения файла {0}: {1}").format(os.path.basename(file_path), e)
```
**Объяснение:** Этот метод достаточно умён. Он проверяет тип проекта (`local` или `github`), чтобы знать, откуда читать файл. Затем, по расширению файла (`.docx`, `.pdf`, или другие), он определяет, как интерпретировать его содержимое. Для DOCX и PDF он использует сторонние библиотеки для извлечения текста. Если это обычный текстовый файл (или код), он просто декодирует его содержимое.

### Создание саммари с помощью ИИ: `_create_summary`

Этот метод отправляет содержимое файла в Google Gemini API с инструкцией создать краткое саммари.

```python
# --- Из файла: summarizer.py ---
class SummarizerWorker(QThread):
    # ...

    def _create_summary(self, file_path: str, content: str) -> str:
        """Создает саммари для контента файла с надежной обработкой ответа."""
        if not content.strip() or not self.generative_model:
            return self.tr("(Файл пуст или модель недоступна)")
        
        # Формируем промпт для ИИ, используя шаблон
        prompt = self.summarization_prompt_template.format(file_path=file_path, file_content=content)
        try:
            if self._is_cancelled: return self.tr("(Отменено)")
            
            # Отправляем промпт в модель Gemini
            response = self.generative_model.generate_content(prompt, request_options={"timeout": 180})

            if self._is_cancelled: return self.tr("(Отменено)")

            # Проверяем и возвращаем текст ответа
            if hasattr(response, "text") and response.text:
                return response.text.strip()
            else:
                reason_text = self.tr("неизвестна")
                if response.prompt_feedback and response.prompt_feedback.block_reason:
                    reason_text = response.prompt_feedback.block_reason.name
                
                error_message = self.tr("Ошибка саммаризации для '{0}': Ответ API не содержит текста (причина: {1}).").format(file_path, reason_text)
                self.error_occurred.emit(error_message)
                return self.tr("(Ошибка: ответ API пуст)")

        except google_exceptions.ResourceExhausted as e:
            msg = self.tr("Исчерпаны квоты API Gemini. Прерывание. Ошибка: {0}").format(e)
            self.error_occurred.emit(msg)
            self.cancel() # Отменяем весь оставшийся анализ
            return self.tr("(Ошибка: Квоты API исчерпаны)")
        except Exception as e:
            error_message = self.tr("Ошибка саммаризации для '{0}': {1}").format(file_path, e)
            self.error_occurred.emit(error_message)
            return self.tr("(Ошибка: {0})").format(type(e).__name__)
```
**Объяснение:** Этот метод использует шаблон промпта (`SUMMARIZATION_PROMPT_RU` или `EN`), чтобы попросить ИИ-модель Gemini создать саммари для заданного файла. Он отправляет запрос, получает ответ и возвращает саммари. Важно, что здесь есть обработка ошибок (например, если ИИ не вернул текст или превышены квоты API), а также постоянные проверки на то, не была ли операция отменена пользователем.

### Разбиение на чанки: `_split_into_chunks`

Этот метод решает, какой "сплиттер" использовать для текущего файла.

```python
# --- Из файла: summarizer.py ---
class SummarizerWorker(QThread):
    # ...

    def _split_into_chunks(self, file_path: str, content: str) -> List[str]:
        """Разбивает контент на чанки."""
        _, file_extension = os.path.splitext(file_path)
        # Определяем язык по расширению файла
        language = TreeSitterSplitter.LANGUAGE_MAP.get(file_extension.lower())
        
        # Если Tree-sitter инициализирован, язык поддерживается и есть карта узлов для него
        if self.ts_splitter and language and self.ts_splitter.is_language_supported(language):
            return self.ts_splitter.split_text(content, language) # Используем Tree-sitter
        else:
            return self.fallback_splitter.split_text(content) # Используем обычный сплиттер
```
**Объяснение:** Метод `_split_into_chunks` очень простой. Он смотрит на расширение файла (например, `.py`, `.js`, `.txt`). Если расширение соответствует одному из языков, поддерживаемых `TreeSitterSplitter` (список `LANGUAGE_MAP`), и `TreeSitterSplitter` был успешно инициализирован, то используется его "умный" метод `split_text`. В противном случае, или если `TreeSitterSplitter` не смог загрузить грамматики, используется `fallback_splitter` (`RecursiveCharacterSplitter`) для простого разбиения текста.

### `TreeSitterSplitter` (умное разбиение кода)

Давайте заглянем в файл `code_splitter.py`, чтобы понять, как работает `TreeSitterSplitter`.

```python
# --- Из файла: code_splitter.py ---
from tree_sitter import Language, Parser

class TreeSitterSplitter:
    # --- НАЧАЛО ВАЖНЫХ ОПРЕДЕЛЕНИЙ ---
    # Список всех языков, для которых у нас скомпилированы грамматики
    ALL_LANGUAGES: Tuple[str, ...] = (
        "python", "javascript", "html", "css", "json",
        "java", "c_sharp", "cpp", "go", "ruby", "rust", "bash", "yaml"
    )

    # Карта расширений файлов к именам языков
    LANGUAGE_MAP: Dict[str, str] = {
        ".py": "python",
        ".js": "javascript",
        ".html": "html",
        ".css": "css",
        ".json": "json",
        ".java": "java",
        ".cs": "c_sharp",
        ".cpp": "cpp",
        ".h": "cpp",
        ".hpp": "cpp",
        ".go": "go",
        ".rb": "ruby",
        ".rs": "rust",
        ".sh": "bash",
        ".yml": "yaml",
        ".yaml": "yaml",
    }
    
    # Карта языков к типам узлов синтаксического дерева, по которым мы будем "резать" код
    SPLIT_NODES_MAP: Dict[str, Tuple[str, ...]] = {
        "python": ("function_definition", "class_definition"),
        "javascript": ("function_declaration", "class_declaration", "method_definition"),
        "java": ("method_declaration", "class_declaration", "interface_declaration"),
        "c_sharp": ("method_declaration", "class_declaration", "struct_declaration", "interface_declaration"),
        "cpp": ("function_definition", "class_specifier", "struct_specifier"),
        "go": ("function_declaration", "method_declaration", "type_spec"),
        "rust": ("function_item", "struct_item", "enum_item", "impl_item"),
        "html": ("element",),
    }
    # --- КОНЕЦ ВАЖНЫХ ОПРЕДЕЛЕНИЙ ---

    def __init__(self, compiled_library_path: str):
        # Загрузка скомпилированных грамматик из файла
        self.library_path = compiled_library_path
        self.parser = Parser()
        self.languages: Dict[str, Language] = {}
        self._load_languages() # Загрузка языковых объектов

        self.fallback_splitter = RecursiveCharacterSplitter(chunk_size=1000, chunk_overlap=150)

    def split_text(self, code: str, language: str) -> List[str]:
        """
        Основной метод для разделения кода на осмысленные чанки.
        """
        if not self.is_language_supported(language):
            return self.fallback_splitter.split_text(code) # Запасной вариант

        lang_obj = self.languages[language]
        self.parser.set_language(lang_obj)
        
        try:
            tree = self.parser.parse(bytes(code, "utf8")) # Строим синтаксическое дерево
            root_node = tree.root_node
        except Exception as e:
            logger.error(f"Ошибка парсинга кода на языке '{language}': {e}. Возвращается единый чанк.")
            return [code] # В случае ошибки возвращаем весь код как один чанк

        target_node_types = self.SPLIT_NODES_MAP.get(language) # Получаем типы узлов для разбиения
        if not target_node_types:
            return self.fallback_splitter.split_text(code) # Запасной вариант, если нет правил

        split_nodes = self._find_split_nodes(root_node, target_node_types) # Ищем узлы для разбиения
        
        if not split_nodes:
            return self.fallback_splitter.split_text(code) # Запасной вариант, если не нашли узлов
            
        chunks = []
        last_end = 0
        split_nodes.sort(key=lambda node: node.start_byte)

        # Проходимся по найденным узлам и извлекаем код между ними и сами узлы
        for node in split_nodes:
            if node.start_byte > last_end:
                intermediate_code = code[last_end:node.start_byte].strip()
                if intermediate_code: chunks.append(intermediate_code)
            
            node_code = node.text.decode('utf-8', errors='ignore').strip()
            if node_code: chunks.append(node_code)
            
            last_end = node.end_byte
            
        if len(code) > last_end:
            remaining_code = code[last_end:].strip()
            if remaining_code: chunks.append(remaining_code)

        # Финальная проверка, если чанк все еще большой, режем его простым сплиттером
        final_chunks = []
        for chunk in chunks:
            if len(chunk) > self.fallback_splitter.chunk_size * 1.2:
                final_chunks.extend(self.fallback_splitter.split_text(chunk))
            else:
                final_chunks.append(chunk)

        return final_chunks
```
**Объяснение:**
*   `TreeSitterSplitter` загружает скомпилированные грамматики (`languages.dll` и т.д.), которые позволяют ему "понимать" синтаксис разных языков программирования.
*   `ALL_LANGUAGES`, `LANGUAGE_MAP` и `SPLIT_NODES_MAP` — это важные "словари", которые сообщают сплиттеру:
    *   Какие языки он поддерживает.
    *   Как сопоставить расширение файла с именем языка.
    *   Какие "строительные блоки" кода (например, `function_definition` для Python, `class_declaration` для Java) считать отдельными чанками.
*   Когда вызывается `split_text`, `TreeSitterSplitter` сначала строит синтаксическое дерево для кода. Затем он ищет в этом дереве узлы, которые соответствуют "разделителям" (функциям, классам) для данного языка, как указано в `SPLIT_NODES_MAP`.
*   Наконец, он извлекает содержимое этих узлов (саму функцию или класс) и код, находящийся *между* ними, создавая таким образом логические "чанки" кода. Если чанки все еще слишком большие, он использует `RecursiveCharacterSplitter` для дальнейшего разбиения.

### `RecursiveCharacterSplitter` (простое разбиение текста)

Этот сплиттер используется для всех файлов, которые не являются кодом или для которых `TreeSitterSplitter` не смог выполнить свою работу.

```python
# --- Из файла: code_splitter.py ---
class RecursiveCharacterSplitter:
    """
    Простой рекурсивный сплиттер текста. Используется как fallback для
    файлов, не являющихся кодом, или для языков, не поддерживаемых TreeSitter.
    """
    def __init__(self, chunk_size: int = 1000, chunk_overlap: int = 150):
        self.chunk_size = chunk_size # Максимальный размер чанка
        self.chunk_overlap = chunk_overlap # Перекрытие между чанками (для сохранения контекста)
        self._separators = ["\n\n", "\n", " ", ""] # Разделители: сначала по абзацам, потом по строкам, потом по словам

    def split_text(self, text: str) -> List[str]:
        """Основной метод для вызова разбиения текста."""
        final_chunks = []
        separator = self._separators[0] # Начинаем с самого "крупного" разделителя (двойной перевод строки - абзац)
        blocks = text.split(separator)
        
        self._split_blocks(blocks, separator, final_chunks) # Рекурсивное разбиение
        return final_chunks
    
    def _split_blocks(self, blocks: List[str], separator: str, final_chunks: List[str]):
        """Рекурсивно разбивает блоки, пока они не станут меньше chunk_size."""
        # ... (логика рекурсивного разбиения на основе длины и разделителей) ...
```
**Объяснение:** `RecursiveCharacterSplitter` — это гораздо более простой сплиттер. Он пытается разбить текст, используя список разделителей (`\n\n` для абзацев, `\n` для строк, пробел для слов). Он начинает с самого "крупного" разделителя (абзацы) и рекурсивно переходит к более мелким, если части текста всё ещё слишком большие. Он также учитывает `chunk_overlap`, чтобы чанки немного перекрывались, сохраняя контекст.

## Заключение

В этой главе мы подробно рассмотрели **Анализатор Проекта (`SummarizerWorker`)** — незаменимого "интеллектуального помощника" CodePilotAI. Мы узнали, как он глубоко анализирует файлы вашего проекта: читает их, создает краткие саммари с помощью ИИ и умно разбивает код на логические фрагменты с использованием `Tree-sitter`.

Благодаря `SummarizerWorker`, [Модель Чата (ChatModel)](03_модель_чата__chatmodel__.md) получает оптимальный и наиболее релевантный контекст для ИИ, что делает ответы Gemini более точными и полезными, при этом эффективно расходуя лимиты токенов. Это ключевой компонент, обеспечивающий умное взаимодействие с вашей кодовой базой.

В следующей главе мы рассмотрим **Менеджер GitHub (`GitHubManager`)**, который помогает `SummarizerWorker` и другим частям приложения взаимодействовать с репозиториями на GitHub, получая информацию о проекте и его файлах.

[Следующая глава: Менеджер GitHub (GitHubManager)](05_менеджер_github__githubmanager__.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)