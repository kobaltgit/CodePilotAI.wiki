# Chapter 7: Окно Просмотра Логов (LogViewerWindow)


Добро пожаловать в заключительную главу нашего руководства по CodePilotAI! В предыдущей главе, [Менеджер Базы Данных (DBManager)](06_менеджер_базы_данных__dbmanager__.md), мы узнали, как приложение хранит всю вашу работу, позволяя вам сохранять и загружать сессии. Но что делать, если что-то идет не так? Если ИИ выдает странный ответ, анализ проекта зависает или приложение ведет себя не так, как ожидалось? Как узнать, что происходит "под капотом"?

Именно здесь на сцену выходит **Окно Просмотра Логов (`LogViewerWindow`)**. Это ваш личный "пульт диагностики" или "черный ящик" приложения, который позволяет в реальном времени видеть все внутренние сообщения, ошибки, предупреждения и этапы выполнения операций.

## Что такое Окно Просмотра Логов (`LogViewerWindow`)?

Представьте, что CodePilotAI — это сложный механизм. Обычный пользовательский интерфейс ([Главное Окно Приложения (MainWindow)](01_главное_окно_приложения__mainwindow__.md)) показывает вам только основные индикаторы и кнопки. Но если что-то сломалось, или вы просто хотите понять, как работают его внутренние шестеренки, вам нужен доступ к более детальной информации.

**Окно Просмотра Логов (`LogViewerWindow`)** — это специализированное окно, которое отображает **логи** приложения. Логи — это записи обо всем, что происходит внутри: когда запускается функция, когда возникает ошибка, когда отправляется запрос к ИИ, сколько токенов было использовано и так далее. Это невероятно ценный инструмент для:

1.  **Отладки и диагностики:** Если приложение зависло или выдало ошибку, логи покажут точную последовательность событий, которая к этому привела, и причину сбоя.
2.  **Понимания работы:** Вы можете наблюдать, как приложение обрабатывает ваш запрос, какие шаги оно предпринимает, как взаимодействует с GitHub или Gemini API.
3.  **Мониторинга в реальном времени:** Логи обновляются мгновенно, как только новая информация записывается в лог-файл, что позволяет наблюдать за процессами в динамике.

Оно решает проблему **непрозрачности** внутренних процессов. Без него, вы бы просто видели, что "что-то не работает", но не знали бы почему.

## Решаем задачу: Диагностика "странного поведения" ИИ

Давайте рассмотрим, как `LogViewerWindow` помогает вам, если ИИ вдруг начинает давать нерелевантные ответы или кажется, что он "забывает" контекст.

1.  Вы работаете с CodePilotAI, задаете вопросы ИИ.
2.  Вдруг, ИИ отвечает очень странно, как будто он не понимает, о чем речь.
3.  Вы открываете `LogViewerWindow` через меню: **"Вид" -> "Показать Логи"**.
4.  В окне логов вы видите поток сообщений. Вы можете увидеть записи, такие как:
    *   `ChatModel: Формирование промпта...`
    *   `ChatModel: Часть истории чата исключена из-за превышения лимита токенов.`
    *   `ChatModel: Недостаточно места для вашего запроса в контекстном окне.`
5.  Вы сразу же понимаете, что проблема не в ИИ, а в том, что ваш запрос или история чата слишком велики, и `ChatModel` была вынуждена обрезать контекст. Это объясняет "забывчивость" ИИ!

Вот как выглядит этот процесс в виде простой схемы:

```mermaid
sequenceDiagram
    participant P as Пользователь
    participant MW as Главное Окно (MainWindow)
    participant LVW as Окно Просмотра Логов (LogViewerWindow)
    participant LFRW as Воркер Чтения Лог-файла (LogFileReaderWorker)
    participant LF as Лог-файл (app.log)

    P->>MW: Замечает странное поведение ИИ
    P->>MW: Открывает меню "Вид" -> "Показать Логи"
    MW->>LVW: Создает и показывает LogViewerWindow
    LVW->>LFRW: Запускает LogFileReaderWorker в отдельном потоке
    loop Непрерывно
        LFRW->>LF: Читает новые строки лога
        LF-->>LFRW: Новая строка лога
        LFRW-->>LVW: Сигнал: new_log_line(строка)
        LVW->>LVW: Добавляет строку в текстовое поле
        LVW->>LVW: (Обновляет подсветку поиска, если активен)
        LVW->>LVW: Прокручивает вниз
    end
    P->>LVW: Изучает логи, находит причину
```

## Ключевые компоненты `LogViewerWindow`

`LogViewerWindow` состоит из двух основных частей:

1.  **`LogViewerWindow` (UI-часть):** Это само окно, которое вы видите. Оно отвечает за:
    *   Отображение текста логов в большом текстовом поле.
    *   Предоставление поля для поиска и кнопок для навигации по найденным совпадениям.
    *   Обеспечение автоматической прокрутки логов вниз при добавлении новых строк.
    *   Подсветку найденного текста поиска.

2.  **`LogFileReaderWorker` (Бэкэнд-часть):** Это "рабочий", который работает в отдельном потоке, чтобы не блокировать интерфейс. Он отвечает за:
    *   **Чтение лог-файла:** Он постоянно следит за основным лог-файлом приложения.
    *   **Отслеживание изменений:** Использует `QFileSystemWatcher` для обнаружения новых записей в файле или его ротации (когда лог-файл становится слишком большим, он переименовывается, и создается новый пустой файл).
    *   **Передачу новых строк:** Как только он обнаруживает новые строки, он отправляет их в `LogViewerWindow` для отображения.
    *   **Паттерн "открыть-прочитать-закрыть":** Он открывает лог-файл только для чтения новых данных, а затем сразу же закрывает его. Это предотвращает блокировку лог-файла и позволяет другим частям приложения (и самой системе логирования) беспрепятственно записывать в него.

Это разделение на UI-часть и "рабочего" в отдельном потоке крайне важно для обеспечения плавности и отзывчивости интерфейса, даже при активной записи логов.

## `LogViewerWindow` под капотом (в коде)

Давайте рассмотрим ключевые части кода.

### Открытие `LogViewerWindow` из `MainWindow`

`MainWindow` (файл `main.py`) отвечает за создание и отображение `LogViewerWindow` при выборе соответствующего пункта меню.

```python
# --- Из файла: main.py ---
class MainWindow(QMainWindow):
    # ... (много другого кода) ...

    def _create_menu(self):
        # ... (меню "Файл") ...
        
        view_menu = menu_bar.addMenu(self.tr("&Вид"))
        # Создаем действие "Показать Логи" и подключаем его
        show_logs_action = QAction(self.tr("Показать &Логи"), self)
        show_logs_action.setShortcut("Ctrl+L") # Горячая клавиша Ctrl+L
        show_logs_action.triggered.connect(self._show_log_viewer)
        view_menu.addAction(show_logs_action)

        # ... (меню "Справка") ...

    @Slot()
    def _show_log_viewer(self):
        """
        Показывает или создает окно просмотра логов.
        """
        # Если окна еще нет, создаем его
        if self._log_viewer_window is None:
            # log_file_path передается в конструктор MainWindow
            self._log_viewer_window = LogViewerWindow(self._log_file_path, self)
            # При уничтожении окна, обнуляем ссылку, чтобы можно было создать его заново
            self._log_viewer_window.destroyed.connect(lambda: setattr(self, '_log_viewer_window', None))
        
        # Показываем окно и делаем его активным
        self._log_viewer_window.show()
        self._log_viewer_window.activateWindow()

```
**Объяснение:** Когда пользователь выбирает "Показать Логи" из меню, метод `_show_log_viewer` проверяет, существует ли уже экземпляр `LogViewerWindow`. Если нет, он создает его, передавая путь к текущему лог-файлу приложения. Важно, что `self._log_viewer_window.destroyed.connect(...)` обеспечивает автоматическое обнуление ссылки на окно после его закрытия, позволяя создать его снова при необходимости.

### Инициализация `LogViewerWindow` и запуск воркера

Конструктор `LogViewerWindow` (файл `log_viewer_window.py`) настраивает UI и запускает поток для чтения логов.

```python
# --- Из файла: log_viewer_window.py ---
class LogViewerWindow(QWidget):
    stop_worker_requested = Signal() # Сигнал для запроса остановки воркера

    def __init__(self, log_file_path: str, parent: Optional[QWidget] = None):
        super().__init__(parent)
        self.setWindowTitle(self.tr("Логи приложения"))
        self.setMinimumSize(800, 600)
        self.setWindowFlag(Qt.WindowType.Window) # Делает его окном верхнего уровня
        self.setAttribute(Qt.WidgetAttribute.WA_DeleteOnClose) # Удаляет виджет после закрытия

        self._log_file_path = log_file_path
        self._thread: Optional[QThread] = None # Поток для воркера
        self._worker: Optional[LogFileReaderWorker] = None # Сам воркер

        self._init_ui() # Инициализация пользовательского интерфейса
        self._start_log_reading() # Запуск чтения логов в отдельном потоке

    def _start_log_reading(self):
        """Запускает поток для чтения лог-файла."""
        if self._thread is not None and self._thread.isRunning():
            logger.debug("LogViewerWindow: Поток чтения логов уже запущен.")
            return

        self._thread = QThread(self) # Создаем новый поток
        self._worker = LogFileReaderWorker(self._log_file_path) # Создаем воркера
        self._worker.moveToThread(self._thread) # Перемещаем воркера в новый поток

        # --- Ключевые соединения между потоком, воркером и окном ---
        self._thread.started.connect(self._worker.run) # Когда поток запустится, вызываем run() воркера
        self.stop_worker_requested.connect(self._worker.stop) # Запрос на остановку воркера
        self._thread.finished.connect(self._worker.deleteLater) # Удаляем воркера, когда поток завершится

        self._worker.new_log_line.connect(self.append_log_line) # Новая строка лога -> отображаем
        self._worker.error_occurred.connect(lambda msg: logger.error(f"Ошибка воркера логов: {msg}"))

        self._thread.start() # Запускаем поток!
        logger.info(f"LogViewerWindow: Запущено чтение логов из {self._log_file_path} в отдельном потоке.")
```
**Объяснение:** В конструкторе `LogViewerWindow` создаются основные элементы UI (`_init_ui`). Самое важное — это `_start_log_reading()`:
1.  Создается `QThread` (это сам поток) и `LogFileReaderWorker` (это объект, который будет *работать* в потоке).
2.  Ключевая строка `self._worker.moveToThread(self._thread)` перемещает `LogFileReaderWorker` в созданный поток. Это гарантирует, что все его операции (чтение файла, работа с `QFileSystemWatcher`) будут выполняться в этом отдельном потоке, не замораживая основной интерфейс.
3.  Настраиваются соединения: `_thread.started` запускает `_worker.run()`, `_worker.new_log_line` вызывает `append_log_line` для обновления UI, а `stop_worker_requested` и `_thread.finished` обеспечивают корректное завершение работы потока при закрытии окна.

### `LogFileReaderWorker`: Чтение и отслеживание лог-файла

`LogFileReaderWorker` работает в отдельном потоке и отвечает за мониторинг лог-файла.

```python
# --- Из файла: log_viewer_window.py ---
class LogFileReaderWorker(QObject):
    new_log_line = Signal(str) # Сигнал для отправки новой строки лога
    error_occurred = Signal(str)
    finished = Signal()

    def __init__(self, log_file_path: str):
        super().__init__()
        self._log_file_path = log_file_path
        self._file_size_at_last_read = 0 # Отслеживаем позицию чтения
        self._watcher = QFileSystemWatcher(self) # Объект для отслеживания изменений файла/директории
        self._watcher.fileChanged.connect(self._on_file_changed)
        self._watcher.directoryChanged.connect(self._on_directory_changed)
        self._is_running = True

    def run(self):
        """Основной метод потока. Запускает отслеживание и первичное чтение."""
        logger.debug(f"LogFileReaderWorker: Метод run() запущен для {self._log_file_path}")
        self._setup_watcher() # Настраиваем QFileSystemWatcher
        if self._is_running:
            self._read_all_current_data() # Читаем все существующие данные
            logger.debug("LogFileReaderWorker: Первичное чтение файла логов завершено.")
        self.thread().exec() # Запускаем цикл обработки событий потока для QFileSystemWatcher
        self.finished.emit() # Сигнал о завершении

    @Slot(str)
    def _on_file_changed(self, path: str):
        """Слот, срабатывающий при изменении файла (новые записи)."""
        if not self._is_running: return
        self._read_all_current_data() # Запускаем чтение новых данных

    @Slot(str)
    def _on_directory_changed(self, path: str):
        """Слот, срабатывающий при изменении директории (обнаружение ротации)."""
        if not self._is_running: return
        log_file_exists_now = os.path.exists(self._log_file_path)
        log_file_currently_watched = self._log_file_path in self._watcher.files()

        if not log_file_exists_now and log_file_currently_watched:
            # Файл исчез (ротация), удаляем из watcher и сбрасываем позицию
            logger.info(self.tr("Файл лога '{0}' исчез. Вероятно, ротация.").format(os.path.basename(self._log_file_path)))
            self._watcher.removePath(self._log_file_path)
            self._file_size_at_last_read = 0
        elif log_file_exists_now and not log_file_currently_watched:
            # Файл появился (новый лог-файл после ротации или при запуске), начинаем отслеживание и чтение
            logger.info(self.tr("Обнаружен файл лога '{0}'. Начинаем отслеживание и читаем с начала.").format(os.path.basename(self._log_file_path)))
            self._watcher.addPath(self._log_file_path)
            self._file_size_at_last_read = 0
            self._read_all_current_data() # Читаем содержимое нового файла
```
**Объяснение:**
*   Метод `run()` запускает основной цикл. Он вызывает `_setup_watcher()` для регистрации лог-файла и его директории для отслеживания изменений. Затем он делает первое полное чтение `_read_all_current_data()`. Наконец, `self.thread().exec()` запускает цикл обработки событий Qt в этом отдельном потоке, что позволяет `QFileSystemWatcher` работать.
*   `_on_file_changed()` срабатывает, когда содержимое лог-файла изменяется (например, добавлена новая строка). Он просто вызывает `_read_all_current_data()` для чтения этих изменений.
*   `_on_directory_changed()` — это умная часть для обработки **ротации логов**. Когда лог-файл становится слишком большим, система логирования может переименовать его (например, `app.log` в `app.log.1`) и создать новый пустой `app.log`. Это приводит к тому, что старый файл "исчезает" из отслеживания, а новый "появляется". `_on_directory_changed` обнаруживает эти события, удаляет старый файл из `QFileSystemWatcher` и добавляет новый, сбрасывая позицию чтения на начало.

### `_read_all_current_data`: Надежное чтение файла

Этот метод реализует паттерн "открыть-прочитать-закрыть", чтобы избежать блокировок файла.

```python
# --- Из файла: log_viewer_window.py ---
class LogFileReaderWorker(QObject):
    # ...

    def _read_all_current_data(self):
        """
        Открывает файл, читает все доступные новые данные с позиции _file_size_at_last_read,
        обновляет _file_size_at_last_read и ЗАКРЫВАЕТ файл.
        """
        if not self._is_running: return
        if not os.path.exists(self._log_file_path):
            self._file_size_at_last_read = 0 # Файл исчез, сбрасываем позицию
            return

        file = None
        stream = None
        try:
            file = QFile(self._log_file_path)
            # Открываем файл только для чтения, как текст, и без буферизации
            if not file.open(QIODevice.OpenModeFlag.ReadOnly | QIODevice.OpenModeFlag.Text | QIODevice.OpenModeFlag.Unbuffered):
                self.error_occurred.emit(self.tr("Не удалось открыть файл лога: {0}").format(file.errorString()))
                return

            stream = QTextStream(file)
            stream.setEncoding(QStringConverter.Encoding.Utf8) # Устанавливаем UTF-8

            current_size = file.size()
            if self._file_size_at_last_read > current_size:
                # Файл был усечен (ротирован) - начинаем читать с начала
                logger.info(self.tr("Файл лога '{0}' усечен. Чтение с начала.").format(os.path.basename(self._log_file_path)))
                file.seek(0)
                self._file_size_at_last_read = 0
            else:
                # Читаем с последней сохраненной позиции
                file.seek(self._file_size_at_last_read)

            while not stream.atEnd(): # Читаем новые строки
                line = stream.readLine()
                if line is not None:
                    self.new_log_line.emit(line) # Отправляем строку в UI
                else: break

            self._file_size_at_last_read = file.pos() # Обновляем позицию чтения
        except Exception as e:
            self.error_occurred.emit(self.tr("Ошибка при чтении лог-файла '{0}': {1}").format(os.path.basename(self._log_file_path), e))
        finally:
            if file and file.isOpen(): # Всегда закрываем файл
                file.close()
```
**Объяснение:**
1.  Этот метод открывает лог-файл с помощью `QFile`. Флаг `QIODevice.OpenModeFlag.Unbuffered` важен для реального времени, так как он минимизирует внутреннюю буферизацию.
2.  Он проверяет `_file_size_at_last_read` по отношению к `current_size` файла. Если файл стал меньше, чем наша последняя позиция чтения, это означает, что он был "усечен" (т.е. ротирован), и чтение нужно начинать с нуля. В противном случае, мы просто продолжаем с того места, где остановились.
3.  Он читает все новые доступные строки (`while not stream.atEnd()`) и для каждой строки излучает сигнал `new_log_line`, который `LogViewerWindow` "слушает".
4.  Наконец, он обновляет `_file_size_at_last_read` и, что критически важно, **всегда закрывает файл** в блоке `finally`. Это гарантирует, что лог-файл никогда не остается постоянно открытым и доступен для записи другим процессам (например, самим механизмом логирования приложения).

### `LogViewerWindow`: Отображение и поиск логов

`LogViewerWindow` получает новые строки от воркера и управляет поиском.

```python
# --- Из файла: log_viewer_window.py ---
class LogViewerWindow(QWidget):
    # ... (init, _init_ui, _start_log_reading) ...

    @Slot(str)
    def append_log_line(self, line: str):
        """Добавляет новую строку лога в текстовое поле и управляет прокруткой."""
        self.log_text_edit.append(line) # Просто добавляем строку
        # Автоматическая прокрутка вниз, если пользователь не прокрутил вверх вручную
        sb = self.log_text_edit.verticalScrollBar()
        if sb.maximum() - sb.value() < 50: # Если скроллбар почти внизу
            sb.setValue(sb.maximum()) # Прокручиваем до конца

        # Если активен поиск, подсвечиваем только добавленную строку (оптимизация)
        if self._current_search_query:
            cursor = self.log_text_edit.textCursor()
            # Устанавливаем курсор в начало только что добавленной строки
            new_line_start_pos = cursor.document().characterCount() - len(line) - 1
            cursor.setPosition(max(0, new_line_start_pos)) # Начинаем поиск с этой позиции

            format = QTextCharFormat()
            format.setBackground(QColor("#a4c639")) # Цвет подсветки

            # Ищем совпадения в этой конкретной строке
            found_cursor = cursor.document().find(self._current_search_query, cursor, 0)
            while not found_cursor.isNull() and found_cursor.position() >= new_line_start_pos:
                found_cursor.mergeCharFormat(format)
                self._search_results_count += 1 # Увеличиваем общий счетчик
                # Продолжаем поиск после текущего совпадения
                found_cursor = cursor.document().find(self._current_search_query, found_cursor, 0)
            self._update_search_status() # Обновляем статус поиска

    def _highlight_search_text(self, text: str):
        """Подсвечивает все найденные совпадения во всем тексте логов."""
        self._current_search_query = text
        self._search_results_count = 0
        self._current_match_index = -1

        doc = self.log_text_edit.document()
        cursor = self.log_text_edit.textCursor()

        # Сначала очищаем всю предыдущую подсветку
        cursor.beginEditBlock()
        format = QTextCharFormat()
        format.setBackground(QColor(Qt.GlobalColor.transparent))
        cursor.select(QTextCursor.SelectionType.Document)
        cursor.mergeCharFormat(format)
        cursor.endEditBlock()

        if not text: return # Если текст поиска пуст, ничего не подсвечиваем

        highlight_format = QTextCharFormat()
        highlight_format.setBackground(QColor("#a4c639")) # Цвет подсветки

        # Ищем и подсвечиваем все совпадения
        cursor = doc.find(text, doc.findConstants().FindStartIndex)
        while not cursor.isNull():
            cursor.mergeCharFormat(highlight_format)
            self._search_results_count += 1
            cursor = doc.find(text, cursor)

        if self._search_results_count > 0:
            self._current_match_index = 0
            self._update_search_status()
            self._scroll_to_match(0) # Прокручиваем к первому совпадению
        else:
             self.search_status_label.setText(self.tr("Поиск: 0/0"))

    def closeEvent(self, event):
        """Перехватывает событие закрытия окна для корректной остановки потока."""
        logger.debug("LogViewerWindow closeEvent triggered. Инициируется остановка потока.")
        self._stop_log_reading() # Вызываем метод для остановки воркера
        event.accept() # Принимаем событие, чтобы окно закрылось

    def _stop_log_reading(self):
        """Инициирует корректную остановку потока чтения логов."""
        logger.debug("Запрос на остановку потока чтения логов...")
        if self._thread and self._thread.isRunning():
            self.stop_worker_requested.emit() # Отправляем сигнал воркеру
            if not self._thread.wait(3000): # Даем 3 секунды на завершение
                logger.warning("Поток чтения логов не завершился штатно. Принудительное завершение.")
                self._thread.terminate() # Крайняя мера
                self._thread.wait()
            logger.debug("Поток чтения логов успешно остановлен.")
        else:
            logger.debug("Поток не был запущен или уже остановлен, пропуск.")
        
        # Обнуляем ссылки после остановки потока
        if self._worker: self._worker.deleteLater(); self._worker = None
        if self._thread: self._thread.deleteLater(); self._thread = None
        
        logger.info("LogViewerWindow: Чтение логов остановлено и ресурсы очищены.")
```
**Объяснение:**
*   `append_log_line()`: Этот слот вызывается `LogFileReaderWorker` при получении новой строки. Он просто добавляет строку в `QTextEdit` и, если активен поиск, старается подсветить совпадения только в этой новой строке, что является оптимизацией для постоянно растущих документов. Также он управляет автоматической прокруткой, чтобы пользователь всегда видел последние логи.
*   `_highlight_search_text()`: Этот метод вызывается при изменении текста в поле поиска. Он сначала удаляет всю предыдущую подсветку, а затем использует `doc.find()` и `cursor.mergeCharFormat()` для поиска и подсветки всех совпадений в документе.
*   `_find_next()` и `_find_previous()` (не показаны, но похожи на реализацию в `MainWindow`): Эти методы перемещают курсор к следующему/предыдущему совпадению, позволяя пользователю легко навигировать по результатам поиска.
*   `closeEvent()` и `_stop_log_reading()`: Это очень важные методы для **корректного завершения работы потока**. Когда окно закрывается, `closeEvent` перехватывает это событие и вызывает `_stop_log_reading`. Этот метод отправляет сигнал `stop_worker_requested` воркеру, который, получив его, выполняет `_worker.stop()`. В `_worker.stop()` происходит очистка ресурсов (`QFileSystemWatcher` отключается от файлов), и цикл событий потока завершается (`self.thread().quit()`). `_thread.wait(3000)` в `LogViewerWindow` ждет, пока поток действительно завершится. Если этого не произойдет за 3 секунды, предпринимается крайняя мера — `_thread.terminate()`. Такой подход гарантирует, что фоновый поток завершит свою работу аккуратно, освободив все ресурсы.

## Заключение

В этой главе мы подробно рассмотрели **Окно Просмотра Логов (`LogViewerWindow`)** и узнали, как этот незаменимый диагностический инструмент позволяет вам наблюдать за внутренними процессами CodePilotAI в реальном времени. Мы увидели, как он отделяет логику чтения файлов (в `LogFileReaderWorker` и отдельном `QThread`) от отображения, обеспечивая плавную работу интерфейса.

`LogViewerWindow` является последним, но не менее важным компонентом в нашем туториале, который дает вам полный контроль и понимание того, что происходит внутри CodePilotAI. Теперь вы можете не только использовать приложение, но и эффективно диагностировать любые проблемы, что делает вас гораздо более опытным пользователем.

Это завершает наш подробный обзор ключевых компонентов CodePilotAI. Надеемся, что эти главы помогли вам глубоко понять архитектуру и принципы работы приложения.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)