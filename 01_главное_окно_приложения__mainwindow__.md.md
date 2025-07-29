# Chapter 1: Главное Окно Приложения (MainWindow)


Добро пожаловать в первое руководство по CodePilotAI! В этой главе мы познакомимся с сердцем нашего приложения — **Главным Окном Приложения**, или `MainWindow`. Именно с ним вы будете взаимодействовать напрямую, когда запустите CodePilotAI.

## Что такое Главное Окно Приложения?

Представьте, что вы пилот самолета, а `CodePilotAI` — это сам самолет. **Главное Окно Приложения (`MainWindow`)** — это ваша кабина пилота: все приборы, дисплеи, рычаги и кнопки, которые позволяют вам управлять полетом. Это "лицо" всего приложения, то, что вы видите и с чем непосредственно взаимодействуете.

**Проблема, которую решает `MainWindow`**: Как сделать так, чтобы пользователь мог легко управлять сложным ИИ-ассистентом, видеть историю чата, настраивать параметры и анализировать код? `MainWindow` собирает все эти визуальные элементы в одном удобном месте.

Когда вы запускаете `CodePilotAI`, вы сразу видите `MainWindow`. Оно включает в себя:
*   Область, где отображается диалог с ИИ.
*   Поле для ввода ваших вопросов и команд.
*   Кнопки для отправки запросов или запуска анализа.
*   Панели настроек, где можно изменить модель ИИ, ключи доступа и другие параметры.
*   Список ваших недавних проектов для быстрого доступа.
*   Прогресс-бар, показывающий ход выполнения длительных операций.

Проще говоря, `MainWindow` отвечает за то, чтобы все элементы интерфейса были на своих местах, чтобы ваши клики и ввод текста обрабатывались, и чтобы вся необходимая информация от ИИ отображалась четко и понятно.

## Ключевые Компоненты Главного Окна

Давайте рассмотрим основные части `MainWindow`, которые вы увидите на экране:

1.  **Левая панель: Недавние проекты**
    *   Здесь отображается список последних проектов, с которыми вы работали. Это очень удобно, чтобы быстро вернуться к старой сессии, не перенастраивая всё заново.
    *   Рядом есть маленькая кнопка "◀" или "▶", которая позволяет свернуть или развернуть эту панель, если вы хотите освободить больше места для чата.

2.  **Центральная часть: Вкладки проекта и Панель анализа**
    *   **Вкладки "GitHub Репозиторий" и "Локальная папка"**: Здесь вы выбираете, откуда брать код для анализа – из онлайн-репозитория GitHub или с вашего локального диска.
    *   **Кнопки "Анализировать" и "Отмена анализа"**: Главные кнопки для запуска и остановки процесса анализа вашего проекта.
    *   **Прогресс-бар**: Визуальный индикатор, который показывает, насколько продвинулся процесс анализа.

3.  **Панель "Настройки"**
    *   В этом разделе вы можете указать и сохранить ваши API-ключи для Google Gemini и GitHub. Без ключа Gemini ИИ не сможет работать.
    *   Здесь же выбирается модель ИИ, устанавливается максимальное количество токенов в ответе, включается или выключается режим RAG (который мы рассмотрим позже) и настраиваются расширения файлов для анализа.
    *   Панель настроек также может быть свернута/развернута для экономии места.

4.  **Панель "Инструкции"**
    *   Это поле для системных инструкций, которые вы можете дать ИИ. Например, попросить его всегда отвечать в определенном стиле или фокусироваться на конкретных аспектах.
    *   Есть возможность сохранять и выбирать готовые шаблоны инструкций.

5.  **Панель поиска по диалогу**
    *   Позволяет быстро найти нужное сообщение в длинной истории чата.

6.  **Область чата (`ChatView`)**
    *   Основное место, где отображается весь ваш диалог с ИИ: ваши вопросы и его ответы.
    *   Ответы ИИ форматируются с подсветкой синтаксиса, чтобы код было удобно читать.

7.  **Поле ввода запроса**
    *   Большое текстовое поле, куда вы пишете свои вопросы и команды для ИИ.

8.  **Кнопки "Отмена" и "Отправить Ctrl ↵"**
    *   "Отправить" — для отправки вашего запроса ИИ.
    *   "Отмена" — для прерывания текущего запроса или анализа.

9.  **Строка состояния (`StatusBar`)**
    *   В самом низу окна отображаются краткие сообщения о текущем состоянии приложения (например, "Анализ завершен", количество токенов) и статус сетевого подключения.

Вот как выглядит схема расположения основных элементов:

```mermaid
graph TD
    A[Главное Окно Приложения] --> B(Панель Недавних Проектов)
    A --> C(Основная Рабочая Область)

    C --> C1(Вкладки Выбора Проекта: GitHub / Локальная Папка)
    C --> C2(Панель Анализа: Анализировать, Прогресс, Просмотреть файлы)
    C --> C3(Панель Настроек: Ключи API, Модель, Токены, RAG, Расширения)
    C --> C4(Панель Инструкций: Системные инструкции, Шаблоны)
    C --> C5(Панель Поиска)
    C --> C6(Область Чата)
    C --> C7(Поле Ввода Запроса)
    C --> C8(Кнопки Управления Диалогом: Отмена, Отправить)

    A --> D(Строка Состояния: Статус, Токены, Сеть)
    A --> E(Меню: Файл, Вид, Язык, Справка)

    style A fill:#ECEFF1,stroke:#333,stroke-width:2px
    style B fill:#F5F5F5,stroke:#9E9E9E
    style C fill:#FFFFFF,stroke:#9E9E9E
    style D fill:#CFD8DC,stroke:#607D8B
    style E fill:#B0BEC5,stroke:#78909C
```

## Как использовать Главное Окно для решения задачи?

Давайте рассмотрим простой сценарий: вы хотите задать вопрос ИИ о коде в вашем локальном проекте.

1.  **Запуск приложения**: Вы запускаете `main.py` (как мы описывали в `README.md`). На экране появляется `MainWindow`.

2.  **Выбор источника проекта**: В центральной части окна вы видите вкладки "GitHub Репозиторий" и "Локальная папка". Для нашего примера вы выберете вкладку "Локальная папка", если она ещё не выбрана.

3.  **Указание папки**: На вкладке "Локальная папка" нажмите кнопку "Выбрать папку..." и укажите путь к папке с вашим проектом.

4.  **Настройка API-ключа**: Если вы ещё не вводили ключ Gemini API, разверните панель "Настройки" (если она свернута). В поле "API Key" введите ваш ключ и нажмите "Сохранить". `MainWindow` немедленно сообщит [Модели Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md) о новом ключе, и его статус обновится.

5.  **Запуск анализа**: Нажмите кнопку "Анализировать". `MainWindow` передаст эту команду [Модели Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md), которая, в свою очередь, поручит [Модели Чата (ChatModel)](03_модель_чата__chatmodel__.md) начать процесс. Прогресс-бар в `MainWindow` будет обновляться, показывая, как идет анализ.

6.  **Ввод и отправка запроса**: После завершения анализа, когда прогресс-бар исчезнет, введите ваш вопрос в поле ввода запроса внизу окна (например, "Как работает функция `_init_ui` в `main.py`?"). Затем нажмите кнопку "Отправить Ctrl ↵".

7.  **Отображение ответа**: `MainWindow` снова получит данные от [Модели Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md) и отобразит ответ ИИ в области чата.

Таким образом, `MainWindow` является вашим центральным пультом управления, позволяя вам видеть состояние приложения, управлять им и получать обратную связь.

## Внутреннее Устройство Главного Окна (Под Капотом)

`MainWindow` спроектировано по принципу **Model-View-ViewModel (MVVM)**, что означает, что оно в основном отвечает за **отображение (View)** информации и сбор **ввода пользователя**. Оно не содержит сложной бизнес-логики. Вместо этого, `MainWindow` "общается" со своим `ViewModel` (в нашем случае это [Модель Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md)), который уже управляет всеми данными и логикой.

### Как `MainWindow` "Разговаривает" с `ViewModel`?

`MainWindow` отправляет команды `ViewModel` через так называемые "сигналы" (подумайте о них как о сообщениях). Например, когда вы нажимаете кнопку "Анализировать", `MainWindow` не начинает анализ самостоятельно. Вместо этого, оно отправляет сигнал "пользователь хочет начать анализ" в [Модель Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md).

Вот упрощенная последовательность действий, когда вы нажимаете кнопку "Анализировать":

```mermaid
sequenceDiagram
    participant P as Пользователь
    participant MW as Главное Окно (MainWindow)
    participant CVM as Модель Представления Чата (ChatViewModel)
    participant CM as Модель Чата (ChatModel)
    participant SW as Анализатор Проекта (SummarizerWorker)

    P->>MW: Кликает кнопку "Анализировать"
    MW->>CVM: Сигнал: startAnalysis()
    CVM->>CM: Вызов: startAnalysis()
    CM->>SW: Запуск анализа в отдельном потоке
    SW-->>CM: (Прогресс анализа)
    CM-->>CVM: (Обновление прогресса и состояния)
    CVM-->>MW: Сигнал: analysisProgress_for_bar_changed(processed, total)
    MW->>MW: Обновляет Прогресс-бар
    SW-->>CM: (Анализ завершен)
    CM-->>CVM: (Анализ завершен)
    CVM-->>MW: Сигнал: analysisStateChanged(false)
    MW->>MW: Скрывает Прогресс-бар
```

### Код: Создание Интерфейса (`_init_ui`)

Большая часть визуальных элементов `MainWindow` создается в методе `_init_ui`. Это как чертеж, по которому располагаются все панели, кнопки и текстовые поля.

```python
# Из main.py
class MainWindow(QMainWindow):
    def __init__(self, view_model: ChatViewModel, log_file_path: str, parent: Optional[QWidget] = None):
        super().__init__(parent)
        self.view_model = view_model # MainWindow хранит ссылку на ChatViewModel
        # ... другие инициализации ...
        self._init_ui() # Здесь создается весь интерфейс
        # ...

    def _init_ui(self):
        self.setWindowTitle(APP_NAME)
        # Установка иконки окна
        icon_path = self._get_resource_path(APP_ICON_FILENAME)
        if os.path.exists(icon_path):
            self.setWindowIcon(QIcon(icon_path))

        central_widget = QWidget()
        self.setCentralWidget(central_widget)
        main_layout = QHBoxLayout(central_widget)

        # --- Создание кнопки для сворачивания панели проектов ---
        self.toggle_projects_button = QPushButton("◀")
        self.toggle_projects_button.setToolTip(self.tr("Свернуть панель проектов"))
        self.toggle_projects_button.setFixedWidth(24)
        main_layout.addWidget(self.toggle_projects_button)

        # --- Создание разделителя (splitter) для панелей ---
        splitter = QSplitter(Qt.Orientation.Horizontal)
        self.main_splitter = splitter
        main_layout.addWidget(splitter, 1)

        # --- Левая панель: Недавние проекты ---
        self.projects_panel = QWidget()
        projects_layout = QVBoxLayout(self.projects_panel)
        projects_layout.setContentsMargins(0, 0, 0, 0)
        projects_label = QLabel(self.tr("<b>Недавние проекты</b>"))
        self.projects_list_widget = QListWidget()
        projects_layout.addWidget(projects_label)
        projects_layout.addWidget(self.projects_list_widget)
        splitter.addWidget(self.projects_panel) # Добавляем левую панель в разделитель

        # --- Правая панель: Основная рабочая область ---
        right_panel = QWidget()
        right_layout = QVBoxLayout(right_panel)
        right_layout.setContentsMargins(0, 0, 0, 0)
        splitter.addWidget(right_panel) # Добавляем правую панель в разделитель

        # --- Далее в right_layout добавляются остальные элементы: вкладки, настройки, чат и т.д. ---
        # Например, создание вкладок выбора проекта:
        self.project_tabs = QTabWidget()
        right_layout.addWidget(self.project_tabs)
        
        # Вкладка GitHub
        github_tab = QWidget()
        github_layout = QVBoxLayout(github_tab)
        self.repo_url_lineedit = QLineEdit()
        self.repo_url_lineedit.setPlaceholderText("https://github.com/user/repository")
        # ... добавление других элементов на вкладку GitHub ...
        github_layout.addWidget(self.repo_url_lineedit)
        self.project_tabs.addTab(github_tab, self.tr("GitHub Репозиторий"))

        # Вкладка Локальная папка
        local_tab = QWidget()
        local_layout = QVBoxLayout(local_tab)
        self.select_local_path_button = QPushButton(self.tr("Выбрать папку..."))
        self.local_path_lineedit = QLineEdit()
        self.local_path_lineedit.setPlaceholderText(self.tr("Путь к локальной папке проекта..."))
        local_layout.addWidget(self.select_local_path_button)
        local_layout.addWidget(self.local_path_lineedit)
        self.project_tabs.addTab(local_tab, self.tr("Локальная папка"))

        # ... (много другого кода для создания кнопок, настроек, чата) ...
        # Прогресс-бар
        self.analysis_progress_bar = QProgressBar()
        self.analysis_progress_bar.setVisible(False) # Изначально скрыт
        right_layout.addWidget(self.analysis_progress_bar)

        # Строка состояния
        status_bar = QStatusBar(self)
        self.setStatusBar(status_bar)
        self.token_status_label = QLabel(self.tr("Токены: ..."))
        status_bar.addPermanentWidget(self.token_status_label)
        self.network_status_light = QLabel("⬤ ")
        status_bar.addPermanentWidget(self.network_status_light)
```
**Объяснение:** В этом коде мы видим, как `MainWindow` создает свою структуру. `central_widget` — это как холст, на котором мы рисуем. `QHBoxLayout` и `QVBoxLayout` — это "коробки", которые помогают упорядочивать виджеты по горизонтали (`H`) или вертикали (`V`). `QSplitter` позволяет пользователю изменять размер панелей (например, левой и правой). Все кнопки, текстовые поля и списки — это стандартные виджеты PySide6. Важно, что `MainWindow` просто *создает* эти элементы; их поведение (что произойдет при нажатии кнопки) определяется связями с `ViewModel`.

### Код: Соединение Сигналов (`_connect_signals`)

После того как все элементы интерфейса созданы, `MainWindow` должен "научиться" реагировать на действия пользователя и на обновления от [Модели Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md). Это делается в методе `_connect_signals`.

```python
# Из main.py
class MainWindow(QMainWindow):
    # ... (методы init и _init_ui) ...

    def _connect_signals(self):
        # 1. Соединяем действия пользователя (сигналы) с методами ViewModel (слотами)
        self.analyze_repo_button.clicked.connect(self.view_model.startAnalysis)
        self.cancel_analysis_button.clicked.connect(self.view_model.cancelAnalysis)
        self.send_button.clicked.connect(lambda: self.view_model.sendMessage(self.input_textedit.toPlainText().strip()))
        self.select_local_path_button.clicked.connect(self.view_model.selectLocalPath)
        self.api_key_save_button.clicked.connect(lambda: self.view_model.saveGeminiApiKey(self.api_key_lineedit.text()))
        # ... другие соединения для настроек, вкладок, поиска и т.д. ...

        # 2. Соединяем сигналы от ViewModel с методами MainWindow для обновления UI
        self.view_model.analysisStateChanged.connect(self._on_analysis_state_changed)
        self.view_model.analysisProgress_for_bar_changed.connect(self._update_analysis_progress_bar)
        self.view_model.networkStatusChanged.connect(self._update_network_status_light)
        self.view_model.canSendChanged.connect(self._update_button_states)
        self.view_model.statusMessageChanged.connect(self._update_status_bar)
        self.view_model.tokenInfoChanged.connect(self.token_status_label.setText)
        self.view_model.chatUpdateRequired.connect(self._render_chat_view)
        # ... и множество других сигналов для обновления всех частей интерфейса ...

    @Slot(bool) # Этот декоратор PySide6 указывает, что метод является слотом
    def _on_analysis_state_changed(self, is_running: bool):
        """Показывает или скрывает прогресс-бар в зависимости от состояния анализа."""
        self.analysis_progress_bar.setVisible(is_running)
        if not is_running:
            self.analysis_progress_bar.setValue(0) # Сбрасываем значение при завершении

    @Slot(int, int)
    def _update_analysis_progress_bar(self, processed: int, total: int):
        """Обновляет значение прогресс-бара."""
        if total > 0:
            self.analysis_progress_bar.setMaximum(total)
            self.analysis_progress_bar.setValue(processed)
            self.analysis_progress_bar.setFormat(f"{processed} / {total}")

    @Slot(bool)
    def _update_network_status_light(self, is_online: bool):
        """Обновляет цвет и подсказку для индикатора сети."""
        if is_online:
            self.network_status_light.setStyleSheet("color: #008000;") # Зеленый
            self.network_status_light.setToolTip(self.tr("Сеть доступна"))
        else:
            self.network_status_light.setStyleSheet("color: #ff6b6b;") # Красный
            self.network_status_light.setToolTip(self.tr("Нет подключения к сети"))
```
**Объяснение:**
*   Первая часть `_connect_signals` показывает, как действия, инициированные пользователем (например, клик по кнопке `analyze_repo_button`), напрямую вызывают методы в `self.view_model`. `MainWindow` не знает, *как* `startAnalysis` или `sendMessage` работают; оно просто просит `ViewModel` сделать это.
*   Вторая часть демонстрирует обратную связь: когда `ViewModel` изменяет какие-либо данные (например, статус анализа или доступность сети), он *излучает* сигнал (например, `analysisStateChanged`). `MainWindow` "слушает" эти сигналы и, получив их, вызывает свои собственные методы (`_on_analysis_state_changed`, `_update_network_status_light`) для обновления соответствующего элемента интерфейса. Это обеспечивает разделение ответственности и делает код более чистым и легким для отладки.

## Заключение

В этой главе мы узнали, что **Главное Окно Приложения (`MainWindow`)** является основным визуальным интерфейсом `CodePilotAI`. Оно служит вашей "кабиной пилота", предоставляя все необходимые элементы для взаимодействия с приложением: от выбора проекта и настройки параметров до ведения диалога с ИИ и отслеживания прогресса.

Мы также увидели, что `MainWindow` не занимается сложной логикой самостоятельно, а действует как "отображение", передавая все пользовательские действия [Модели Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md) и обновляя свой внешний вид в ответ на сигналы от неё.

В следующей главе мы погрузимся глубже в работу [Модели Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md), чтобы понять, как она обрабатывает запросы `MainWindow` и управляет данными для отображения.

[Следующая глава: Модель Представления Чата (ChatViewModel)](02_модель_представления_чата__chatviewmodel__.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)