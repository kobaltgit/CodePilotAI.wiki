# Chapter 3: Модель Чата (ChatModel)


Добро пожаловать в третью главу нашего погружения в CodePilotAI! В предыдущей главе, [Модель Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md), мы узнали, что `ChatViewModel` выступает в роли "бортового компьютера", который форматирует данные для [Главного Окна (MainWindow)](01_главное_окно_приложения__mainwindow__.md) и передает ему команды пользователя. Но что происходит, когда `ChatViewModel` получает команду, требующую сложной логики, например, "отправить сообщение ИИ" или "проанализировать проект"?

Именно здесь на сцену выходит **Модель Чата (`ChatModel`)**. Если `MainWindow` — это панель управления, а `ChatViewModel` — бортовой компьютер, то `ChatModel` — это **двигатель** и **топливный бак** нашего приложения. Она содержит всю основную логику и хранит *реальные* данные, а не только их представление для пользователя.

## Что такое Модель Чата (`ChatModel`)?

`ChatModel` — это самое "сердце" CodePilotAI. Ее основная задача — управлять **всем, что связано с текущей сессией и взаимодействием с внешними сервисами**.

Она решает следующие ключевые проблемы:

1.  **Хранение основных данных:** Вся история диалога с ИИ, выбранные настройки (модель ИИ, токены), а также проанализированные данные проекта (саммари файлов, чанки кода) — все это живет внутри `ChatModel`. Представьте ее как центральное хранилище всей информации о вашем текущем "полете".
2.  **Управление ИИ-взаимодействием:** `ChatModel` отвечает за то, чтобы ваши запросы правильно формировались, отправлялись в Google Gemini API, а полученные ответы обрабатывались и добавлялись в историю. Она "знает", как разговаривать с ИИ.
3.  **Организация анализа проекта:** Когда вы просите проанализировать код, `ChatModel` координирует этот процесс, запуская специальный "рабочий" поток ([Анализатор Проекта (SummarizerWorker)](04_анализатор_проекта__summarizerworker__.md)), который делает всю тяжелую работу по чтению и обработке файлов.
4.  **Управление API-ключами:** Она загружает ключи из файла `.env`, сохраняет их и проверяет их статус.
5.  **Уведомление других:** Как и `ChatViewModel`, `ChatModel` также "излучает" сигналы, когда происходят важные изменения (например, обновилась история чата, завершился анализ), чтобы `ChatViewModel` и `MainWindow` могли соответствующим образом обновиться.

Таким образом, `ChatModel` — это главный дирижер, который управляет всеми внутренними процессами: от загрузки ключей API до подготовки запросов для языковой модели Google Gemini и обработки ее ответов. Она заботится о том, чтобы вся логика работала слаженно, и сообщает другим частям приложения о произошедших изменениях.

## Решаем задачу: Отправка сообщения ИИ (повторно)

Давайте снова рассмотрим сценарий, когда вы вводите запрос и отправляете его ИИ, но теперь сфокусируемся на роли `ChatModel`.

1.  Вы набираете текст в поле ввода в [Главном Окне (MainWindow)](01_главное_окно_приложения__mainwindow__.md) и нажимаете "Отправить".
2.  `MainWindow` вызывает `sendMessage(текст_запроса)` в [Модели Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md).
3.  `ChatViewModel` получает текст и передает его дальше — вызывая `send_request_to_api(текст_запроса)` **в `ChatModel`**.
4.  **`ChatModel` (вот что происходит внутри!):**
    *   Добавляет ваш запрос в свою внутреннюю историю чата.
    *   Проверяет, все ли готово для отправки запроса (загружен ли API-ключ, не идет ли уже другой запрос).
    *   Формирует полный запрос для ИИ, включая системные инструкции, проанализированный контекст проекта (если он есть и активен режим RAG) и предыдущие сообщения из истории чата (умно управляя размером, чтобы не превысить лимит токенов).
    *   Запускает отдельный "рабочий" поток (`GeminiWorker`), чтобы отправить этот запрос в Google Gemini API, не блокируя основной интерфейс.
    *   Когда `GeminiWorker` возвращает ответ от ИИ, `ChatModel` добавляет его в историю чата.
    *   `ChatModel` излучает сигналы (`historyChanged`, `apiResponseReceived`), чтобы сообщить `ChatViewModel` об обновлении.
5.  `ChatViewModel` получает эти сигналы, форматирует данные и сообщает `MainWindow` обновить интерфейс.
6.  `MainWindow` отображает ответ ИИ.

Вот как выглядит весь процесс, включая `ChatModel`:

```mermaid
sequenceDiagram
    participant P as Пользователь
    participant MW as Главное Окно (MainWindow)
    participant CVM as Модель Представления Чата (ChatViewModel)
    participant CM as Модель Чата (ChatModel)
    participant GW as GeminiWorker (Воркер API)
    participant LM as Языковая Модель (Gemini API)

    P->>MW: Вводит запрос и нажимает "Отправить"
    MW->>CVM: Вызов: sendMessage(текст_запроса)
    CVM->>CM: Вызов: send_request_to_api(текст_запроса)
    CM->>CM: 1. Добавляет запрос в историю
    CM->>CM: 2. Формирует полный промпт
    CM->>GW: 3. Запускает GeminiWorker (отправка в API)
    GW->>LM: Отправляет промпт
    LM-->>GW: Возвращает ответ ИИ
    GW-->>CM: Сигнал: response_received(ответ_ИИ)
    CM->>CM: 4. Добавляет ответ в историю
    CM-->>CVM: Сигнал: historyChanged(обновленная_история)
    CM-->>CVM: Сигнал: apiResponseReceived(ответ_ИИ)
    CVM->>CVM: Форматирует ответ для UI
    CVM-->>MW: Сигнал: chatUpdateRequired(нужно обновить чат)
    MW->>CVM: Запрос: getChatHistoryForView()
    CVM-->>MW: Возврат: отформатированная история
    MW->>MW: Отображает обновленный чат
```

Как видите, `ChatModel` — это центральный узел, который связывает действия пользователя с мощью языковой модели и данными вашего проекта.

## `ChatModel` под капотом (в коде)

Давайте заглянем в упрощенные фрагменты кода `chat_model.py`, чтобы понять, как `ChatModel` реализует эти функции.

### Инициализация: Подготовка двигателя

При запуске `ChatModel` она не только инициализирует свои внутренние переменные, но и пытается загрузить ваши API-ключи, что критически важно для дальнейшей работы.

```python
# --- Файл: chat_model.py ---
class ChatModel(QObject):
    # ... (объявления сигналов) ...

    def __init__(self, app_lang: str = 'en', parent=None):
        super().__init__(parent)
        self._app_language = app_lang

        # --- Состояние аутентификации ---
        self._gemini_api_key: Optional[str] = None
        self._gemini_api_key_loaded: bool = False
        # ... (много других переменных для хранения состояния сессии, настроек и т.д.) ...

        # --- Воркеры и менеджеры ---
        self._gemini_worker: Optional[GeminiWorker] = None # Ссылка на активный воркер Gemini
        self._analysis_worker: Optional[SummarizerWorker] = None # Воркер для анализа
        self._github_manager: Optional[GitHubManager] = None # Менеджер для работы с GitHub

        self._load_credentials() # <--- Самая важная строка: пытаемся загрузить ключи!
        self.new_session() # Начинаем новую сессию
```
**Объяснение:** В конструкторе `ChatModel` создаются все необходимые переменные для хранения состояния (история чата, настройки, данные проекта). Важно, что она сразу же вызывает `_load_credentials()`, чтобы получить доступ к вашим API-ключам, без которых большая часть функциональности будет недоступна.

### Загрузка и инициализация ключей API

Метод `_load_credentials` отвечает за чтение ключей из файла `.env` и, что очень важно, за инициализацию клиента Google Gemini API, а также получение списка доступных моделей.

```python
# --- Файл: chat_model.py ---
class ChatModel(QObject):
    # ... (методы init) ...

    def _load_credentials(self):
        load_dotenv(dotenv_path=self._dotenv_path, override=True) # Загружаем переменные из .env
        self._gemini_api_key = os.getenv("GEMINI_API_KEY")
        self._gemini_api_key_loaded = bool(self._gemini_api_key)
        status = self.tr("Загружен") if self._gemini_api_key_loaded else self.tr("Не найден!")
        self.geminiApiKeyStatusChanged.emit(self._gemini_api_key_loaded, self.tr("Ключ API: {0}").format(status))

        # Инициализируем Gemini API и получаем список моделей
        self._initialize_gemini() 

        self._github_token = os.getenv("GITHUB_TOKEN")
        self._github_token_loaded = bool(self._github_token)
        # ... (похожая логика для токена GitHub) ...
```
**Объяснение:** Этот метод использует библиотеку `python-dotenv` для чтения ключей. Затем он устанавливает внутренние флаги (`_gemini_api_key_loaded`) и излучает сигналы (`geminiApiKeyStatusChanged`), чтобы [Модель Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md) могла обновить индикатор статуса в интерфейсе. Самое главное — вызывается `_initialize_gemini()`, который настраивает соединение с Google API.

### Конфигурация Gemini API

`_initialize_gemini` — это сердце взаимодействия с API Gemini. Здесь происходит фактическая настройка библиотеки `google-generativeai` и получение списка доступных моделей.

```python
# --- Файл: chat_model.py ---
class ChatModel(QObject):
    # ...

    def _initialize_gemini(self):
        """
        Инициализирует глобальный API клиент Gemini и получает список доступных моделей.
        Вызывается при загрузке ключа API или смене модели.
        """
        if not self._gemini_api_key:
            # Если ключа нет, сообщаем об этом и очищаем список моделей
            self.geminiApiKeyStatusChanged.emit(False, self.tr("Ключ API: Отсутствует"))
            self._available_models = []
            self.availableModelsChanged.emit([])
            return

        try:
            genai.configure(api_key=self._gemini_api_key) # <--- Самая важная строка!
            logger.info("ChatModel: Получение списка моделей Gemini...")
            models = genai.list_models() # Запрашиваем список доступных моделей
            self._available_models = sorted([m.name.replace("models/", "") 
                                             for m in models if 'generateContent' in m.supported_generation_methods])
            self.availableModelsChanged.emit(self._available_models)
            logger.info(f"ChatModel: Список моделей ({len(self._available_models)}) успешно получен.")

            # Проверка, что выбранная модель доступна, и установка первой доступной при необходимости
            if self._model_name not in self._available_models:
                # ... (логика выбора первой доступной модели) ...

            self.geminiApiKeyStatusChanged.emit(True, self.tr("Ключ API: Загружен"))
            self.statusMessage.emit(self.tr("API Gemini сконфигурирован."), 3000)

        except Exception as e:
            err_msg = self.tr("Ошибка конфигурации API Gemini или получения списка моделей: {0}").format(e)
            logger.error(err_msg, exc_info=True)
            self.geminiApiKeyStatusChanged.emit(False, self.tr("Ключ API: Ошибка!"))
            self._available_models = [] # Очищаем список при ошибке
            self._model_name = ""
            self.availableModelsChanged.emit([])
```
**Объяснение:** `genai.configure(api_key=self._gemini_api_key)` — это команда, которая устанавливает ваш API-ключ для всей библиотеки `google-generativeai`. Затем `genai.list_models()` запрашивает у Google список всех моделей, к которым у вас есть доступ. `ChatModel` сохраняет этот список и излучает сигнал `availableModelsChanged`, чтобы [Модель Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md) могла обновить выпадающий список моделей в настройках.

### Отправка запроса в API: `send_request_to_api`

Этот метод является точкой входа для всех пользовательских запросов к ИИ. Он получает запрос, добавляет его в историю, формирует окончательный промпт (с учетом контекста проекта и истории) и запускает `GeminiWorker` в отдельном потоке.

```python
# --- Файл: chat_model.py ---
class ChatModel(QObject):
    # ...

    def send_request_to_api(self, user_input: str):
        # 1. Проверки на готовность (ключ загружен, нет активного запроса)
        if not self._is_ready_for_request(): return
        if not user_input.strip():
            self.statusMessage.emit(self.tr("Введите ваш запрос."), 3000); return

        self.add_user_message(user_input.strip()) # Добавляем сообщение пользователя в историю
        self.apiRequestStarted.emit() # Сообщаем UI, что запрос начат (например, показать лоадер)

        self.statusMessage.emit(self.tr("Формирование промпта..."), 0)

        # 2. Формируем финальный промпт со всей информацией (инструкции, контекст, история)
        final_prompt_parts = self._build_final_prompt() 
        if not final_prompt_parts: return # Если промпт не сформирован, выходим

        self.statusMessage.emit(self.tr("Отправка запроса ({0} т.)...").format(self._current_prompt_tokens), 0)

        # 3. Запускаем GeminiWorker в отдельном потоке
        # Очистка предыдущего воркера, если он вдруг остался активным
        if self._gemini_worker and self._gemini_worker.isRunning():
            self._gemini_worker.cancel(); self._gemini_worker.wait(1000)
            # ... (логика принудительного завершения, если не отменился) ...

        self._gemini_worker = GeminiWorker( # Создаем новый воркер
            api_key=self._gemini_api_key,
            model_name=self._model_name,
            prompt_parts=final_prompt_parts,
            max_output_tokens=self._max_output_tokens,
        )

        # 4. Подключаем сигналы воркера к методам ChatModel
        self._gemini_worker.response_received.connect(self._on_api_response_received)
        self._gemini_worker.error_occurred.connect(self._handle_final_api_error)
        self._gemini_worker.finished_work.connect(self.apiRequestFinished) # Сигнал о завершении
        self._gemini_worker.finished_work.connect(lambda: setattr(self, '_gemini_worker', None)) # Обнуляем ссылку
        
        self._gemini_worker.start() # Запускаем воркер!
```
**Объяснение:** Этот метод делает несколько важных вещей:
1.  Он добавляет сообщение пользователя в `_chat_history`, чтобы оно сохранилось.
2.  Вызывает `_build_final_prompt()` — это очень важный метод, который собирает воедино системные инструкции, проанализированный код проекта и историю чата, чтобы языковая модель получила максимально полный и релевантный контекст. Он также следит за **лимитами токенов**, чтобы промпт не оказался слишком длинным.
3.  Создает экземпляр `GeminiWorker` (который, как мы видим в `chat_model.py`, сам является `QThread` — то есть, он будет работать в отдельном потоке).
4.  Подключает сигналы `GeminiWorker` к своим собственным слотам (`_on_api_response_received`, `_handle_final_api_error`), чтобы получать результаты работы или ошибки.
5.  Запускает `GeminiWorker.start()`, что начинает выполнение запроса к ИИ в фоновом режиме, не замораживая интерфейс.

### Формирование промпта: `_build_final_prompt`

Этот метод — один из самых сложных, так как он динамически формирует запрос для ИИ, балансируя между системными инструкциями, контекстом проекта и историей чата, чтобы уложиться в лимиты токенов языковой модели.

```python
# --- Файл: chat_model.py ---
class ChatModel(QObject):
    # ...

    def _build_final_prompt(self) -> List[Dict[str, Any]]:
        prompt_token_budget = CONTEXT_WINDOW_LIMIT - self._max_output_tokens # Бюджет на запрос
        current_tokens = 0
        final_prompt_parts = []

        # 1. Системные инструкции: Всегда добавляются первыми
        instructions_text = self._build_system_instructions()
        instructions_part = [{"role": "user", "parts": [instructions_text]},
                             {"role": "model", "parts": [self.tr("OK. Я готов к работе.")]}]
        instr_tokens = _count_tokens_helper(instructions_part) # Подсчет токенов
        if current_tokens + instr_tokens < prompt_token_budget:
            final_prompt_parts.extend(instructions_part); current_tokens += instr_tokens
        else: # Если инструкции слишком длинные, это ошибка
            self.apiErrorOccurred.emit(self.tr("Системные инструкции слишком длинные и не помещаются в контекст.")); return []

        # 2. Контекст проекта (саммари, чанки или полные файлы), если RAG включен
        if self._project_context:
            context_str = self._build_context_string(prompt_token_budget - current_tokens) # Собираем контекст с учетом бюджета
            if context_str:
                context_part = [{"role": "user", "parts": [self.tr("**Контекст из файлов проекта:**\n{0}").format(context_str)]},
                                {"role": "model", "parts": [self.tr("OK. Контекст получен.")]}]
                context_tokens = _count_tokens_helper(context_part)
                if context_tokens is None: # Ошибка подсчета, пропускаем
                    self.apiIntermediateStep.emit(self.tr("Ошибка подсчета токенов для контекста. Контекст проекта пропущен."))
                elif current_tokens + context_tokens < prompt_token_budget:
                    final_prompt_parts.extend(context_part); current_tokens += context_tokens
                else: # Если контекст не влез целиком, обрезаем
                    self.apiIntermediateStep.emit(self.tr("Контекст проекта частично исключен из-за превышения лимита токенов."))

        # 3. История чата: Добавляем сообщения, начиная с последних, пока есть место
        history_to_consider = self._chat_history[:-1] # Все, кроме последнего запроса пользователя
        for message in reversed(history_to_consider):
            if message.get("excluded", False): continue # Пропускаем исключенные
            cleaned_message = clean_message(message)
            message_tokens = _count_tokens_helper([cleaned_message])
            if message_tokens is None: continue # Ошибка подсчета, пропускаем
            if current_tokens + message_tokens <= prompt_token_budget:
                history_part.insert(0, cleaned_message); current_tokens += message_tokens
            else:
                self.apiIntermediateStep.emit(self.tr("Часть истории чата исключена из-за превышения лимита токенов.")); break

        final_prompt_parts.extend(history_part)

        # 4. Последний запрос пользователя: Добавляется всегда в конце
        last_user_message = self._chat_history[-1]
        cleaned_last_message = clean_message(last_user_message)
        last_message_tokens = _count_tokens_helper([cleaned_last_message])
        if last_message_tokens is None or (current_tokens + last_message_tokens > prompt_token_budget):
            self.apiErrorOccurred.emit(self.tr("Недостаточно места для вашего запроса в контекстном окне.")); return []

        final_prompt_parts.append(cleaned_last_message); current_tokens += last_message_tokens

        # ... (логика для обеспечения чередования ролей "user" / "model" для API) ...

        self.tokenCountUpdated.emit(current_tokens, CONTEXT_WINDOW_LIMIT) # Обновляем счетчик токенов в UI
        return final_prompt_parts
```
**Объяснение:** Этот метод тщательно строит "письмо" для ИИ. Он сначала добавляет системные инструкции, затем, если включен RAG, пытается включить саммари и чанки вашего кода. После этого он добавляет сообщения из вашей истории чата, начиная с самых новых, пока хватает места в "контекстном окне" (лимит токенов). И в самом конце, всегда добавляется ваш текущий вопрос. Если что-то не помещается, `ChatModel` либо исключает старые части, либо сообщает об ошибке, если даже текущий запрос слишком большой.

### Обработка ответа от API: `_on_api_response_received`

Когда `GeminiWorker` завершает свою работу и отправляет ответ от ИИ, `ChatModel` получает его в этом слоте.

```python
# --- Файл: chat_model.py ---
class ChatModel(QObject):
    # ...
    apiResponseReceived = Signal(str) # Сигнал, что получен ответ от API
    historyChanged = Signal(list) # Сигнал, что история чата изменилась

    @Slot(str)
    def _on_api_response_received(self, response_text: str):
        """
        Обрабатывает полученный текстовый ответ от GeminiWorker.
        Добавляет его в историю чата и сообщает UI.
        """
        self.add_model_response(response_text) # Добавляем ответ ИИ в историю
        self.apiResponseReceived.emit(response_text) # Сообщаем ViewModel, что ответ получен
```
**Объяснение:** Это очень простой, но критически важный метод. Он берет полученный текст от ИИ, добавляет его в `_chat_history` (с ролью "model"), и затем излучает сигнал `apiResponseReceived`, а также `historyChanged`. `ChatViewModel` "слушает" эти сигналы и инициирует обновление интерфейса в [Главном Окне (MainWindow)](01_главное_окно_приложения__mainwindow__.md).

### Запуск анализа проекта: `start_project_analysis`

Когда пользователь нажимает "Анализировать" в [Главном Окне (MainWindow)](01_главное_окно_приложения__mainwindow__.md), `ChatViewModel` передает эту команду в `ChatModel` через этот метод.

```python
# --- Файл: chat_model.py ---
class ChatModel(QObject):
    # ...
    analysisStarted = Signal() # Сигнал, что анализ начался
    analysisProgressUpdated = Signal(int, int, str) # Прогресс анализа
    analysisFinished = Signal() # Анализ завершен
    fileSummariesChanged = Signal(dict) # Саммери файлов для UI

    def start_project_analysis(self):
        """Запускает анализ проекта, независимо от его типа (GitHub или локальный)."""
        is_ready, error_msg = self._is_ready_for_analysis()
        if not is_ready:
            self.analysisError.emit(error_msg); return

        if self._analysis_thread and self._analysis_thread.isRunning():
            self.statusMessage.emit(self.tr("Анализ уже запущен."), 3000); return

        self._clear_project_context() # Очищаем старые данные анализа

        self.statusMessage.emit(self.tr("Поиск файлов для анализа..."), 0)
        file_paths = self._get_file_paths_for_analysis() # Собираем пути к файлам
        if not file_paths:
            self.analysisError.emit(self.tr("Не найдено подходящих файлов для анализа.")); return

        self.analysisStarted.emit() # Сообщаем UI, что анализ начат

        # Создаем SummarizerWorker (который сам является QThread)
        self._analysis_worker = SummarizerWorker(
            file_paths=file_paths,
            project_type=self._project_type,
            # ... (другие параметры для воркера: менеджер GitHub, API-ключ Gemini и т.д.) ...
            rag_enabled=self._rag_enabled,
            gemini_api_key=self._gemini_api_key,
            model_name=self._model_name,
            app_lang=self._app_language
        )

        # Подключаем сигналы воркера к методам ChatModel
        self._analysis_worker.context_data_ready.connect(self._on_context_data_ready)
        self._analysis_worker.file_summarized.connect(self._on_file_summarized)
        self._analysis_worker.progress_updated.connect(self.analysisProgressUpdated)
        self._analysis_worker.error_occurred.connect(self.analysisError)
        self._analysis_worker.finished.connect(self._on_analysis_finished)
        self._analysis_worker.finished.connect(lambda: setattr(self, '_analysis_worker', None))
        self._analysis_worker.finished.connect(lambda: setattr(self, '_analysis_thread', None))

        self._analysis_thread = self._analysis_worker # Worker сам является потоком
        self._analysis_thread.start() # Запускаем поток!
```
**Объяснение:**
1.  Сначала `ChatModel` очищает все предыдущие данные анализа (`_clear_project_context()`).
2.  Затем она определяет, какие файлы должны быть проанализированы (`_get_file_paths_for_analysis()`), основываясь на типе проекта (GitHub или локальный) и выбранных расширениях.
3.  Она создает экземпляр `SummarizerWorker` ([Анализатор Проекта (SummarizerWorker)](04_анализатор_проекта__summarizerworker__.md)) и передает ему все необходимые данные для работы (пути к файлам, ключи API, режим RAG). `SummarizerWorker` тоже является `QThread` и будет работать в отдельном потоке.
4.  `ChatModel` подключает сигналы `SummarizerWorker` (например, `progress_updated`, `context_data_ready`) к своим собственным слотам, чтобы получать обновления о ходе анализа и готовые данные.
5.  Наконец, она запускает `SummarizerWorker.start()`, initiating the file analysis.

### Прием данных анализа: `_on_context_data_ready` и `_on_file_summarized`

Когда `SummarizerWorker` завершает обработку файла (создание саммари, разбиение на чанки или чтение полного файла), он отправляет эти данные обратно в `ChatModel` через сигналы.

```python
# --- Файл: chat_model.py ---
class ChatModel(QObject):
    # ...
    projectDataChanged = Signal()
    fileSummariesChanged = Signal(dict)

    @Slot(list)
    def _on_context_data_ready(self, context_data_batch: List[Dict[str, Any]]):
        """
        Принимает пакет данных (саммари, чанки, полные файлы) от воркера
        и добавляет их в общий _project_context.
        """
        self._project_context.extend(context_data_batch) # Добавляем данные в основной контекст
        self._mark_dirty() # Помечаем сессию как "измененную", чтобы предложить сохранить

    @Slot(str, str)
    def _on_file_summarized(self, file_path: str, summary: str):
        """
        Обновляет словарь саммари для отображения в UI.
        Этот метод нужен только для обновления панели "Проанализированные файлы" в интерфейсе.
        """
        self._file_summaries_for_display[file_path] = summary # Сохраняем для отображения
        self.fileSummariesChanged.emit(self._file_summaries_for_display) # Сообщаем UI об обновлении
```
**Объяснение:** `ChatModel` получает структурированные данные от `SummarizerWorker`. Основной контекст (`_project_context`) используется для формирования промптов для ИИ. Отдельный словарь (`_file_summaries_for_display`) используется для отображения списка файлов и их саммари в интерфейсе, излучая `fileSummariesChanged`.

## Заключение

В этой главе мы глубоко погрузились в **Модель Чата (`ChatModel`)** и убедились, что она действительно является "сердцем" CodePilotAI. Она управляет всеми ключевыми данными сессии (история чата, настройки, контекст проекта) и координирует наиболее сложные операции: взаимодействие с Google Gemini API и анализ файлов проекта.

Мы увидели, как `ChatModel` берет на себя ответственность за формирование запросов, запуск фоновых задач (через `GeminiWorker` и `SummarizerWorker`) и обработку их результатов, а также за уведомление других частей приложения о любых изменениях.

В следующей главе мы рассмотрим компонент, который помогает `ChatModel` выполнять одну из самых трудоемких задач — [Анализатор Проекта (SummarizerWorker)](04_анализатор_проекта__summarizerworker__.md), который отвечает за чтение, суммаризацию и разбиение файлов вашего проекта на умные "чанки".

[Следующая глава: Анализатор Проекта (SummarizerWorker)](04_анализатор_проекта__summarizerworker__.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)