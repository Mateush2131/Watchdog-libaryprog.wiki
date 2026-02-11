# Модуль handlers.py
## Реализация обработчика событий файловой системы

---

## 1. Назначение модуля

Модуль содержит класс `BackupHandler`, наследующий `PatternMatchingEventHandler`. 
Он определяет логику реакции на события файловой системы:
- Создание файла
- Изменение файла
- Удаление файла
- Перемещение/переименование файла

---

## 2. Класс BackupHandler

```python
class BackupHandler(PatternMatchingEventHandler):
    """
    Обработчик событий файловой системы с фильтрацией по шаблонам.
    
    Атрибуты:
        backup_dir (Path): директория для хранения резервных копий
        log_file (Path): путь к файлу лога
    """

PatternMatchingEventHandler — встроенный класс Watchdog

Автоматически фильтрует события по patterns и ignore_patterns

Требует переопределения методов on_created, on_modified и др.


def __init__(self, backup_dir="backup", log_file="backup_log.txt"):
    # 1. Определение шаблонов отслеживаемых файлов
    patterns = [
        "*.py",      # Python скрипты
        "*.txt",     # Текстовые файлы
        "*.ipynb",   # Jupyter notebooks
        "*.md",      # Markdown документация
        "*.cpp",     # C++ исходники
        "*.h"        # C++ заголовки
    ]
    
    # 2. Определение шаблонов для игнорирования
    ignore_patterns = [
        "~*",           # Временные файлы редакторов
        "*.tmp",        # Временные файлы
        "*.temp",       # Временные файлы
        "*.bak",        # Резервные копии
        ".git/*",       # Git директория
        "__pycache__/*" # Кэш Python
    ]
    
    # 3. Инициализация родительского класса
    super().__init__(
        patterns=patterns,
        ignore_patterns=ignore_patterns,
        ignore_directories=True,   # Не обрабатывать события от папок
        case_sensitive=False      # Регистронезависимый режим
    )
    
    # 4. Настройка директории для копий
    self.backup_dir = Path(backup_dir)
    self.backup_dir.mkdir(exist_ok=True)  # Создать, если не существует
    
    # 5. Настройка файла лога
    self.log_file = self.backup_dir / log_file
    self._init_log()


Метод _create_backup()


def _create_backup(self, src_path, reason="modified"):
    """
    Создаёт резервную копию файла с временной меткой.
    
    Аргументы:
        src_path: путь к исходному файлу (str или Path)
        reason: причина создания копии (для лога)
    
    Возвращает:
        None
    """
    
    # 1. Проверка существования файла
    src = Path(src_path)
    if not src.exists():
        self._log(f"File not found: {src.name}", "WARNING")
        return
    
    # 2. Генерация временной метки
    timestamp = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
    # Формат: 2026-02-11_15-30-22
    
    # 3. Формирование имени файла копии
    backup_name = f"{timestamp}_{src.name}"
    # Результат: 2026-02-11_15-30-22_лаба1.py
    
    # 4. Полный путь к копии
    backup_path = self.backup_dir / backup_name
    
    # 5. Копирование файла
    shutil.copy2(src, backup_path)
    # copy2 сохраняет метаданные (время создания, права доступа)
    
    # 6. Логирование операции
    size_kb = src.stat().st_size / 1024
    self._log(f"{src.name} -> {backup_name} ({size_kb:.1f} KB)")

Обоснование формата имени:

Лексикографическая сортировка совпадает с хронологической

Быстрый поиск файлов по дате

Удобство при восстановлении

Методы-обработчики событий

on_created() — создание файла
def on_created(self, event):
    """Вызывается при создании файла."""
    if not event.is_directory:
        time.sleep(0.2)  # Ожидание завершения записи
        self._create_backup(event.src_path, "created")


on_modified() — изменение файла

def on_modified(self, event):
    """Вызывается при изменении файла."""
    if not event.is_directory:
        time.sleep(0.3)  # Увеличенная задержка для больших файлов
        self._create_backup(event.src_path, "modified")

on_deleted() — удаление файла

def on_deleted(self, event):
    """Вызывается при удалении файла."""
    if not event.is_directory:
        self._log(f"Deleted: {Path(event.src_path).name}", "WARNING")

on_moved() — перемещение/переименование

def on_moved(self, event):
    """Вызывается при перемещении или переименовании."""
    if not event.is_directory:
        src_name = Path(event.src_path).name
        dst_name = Path(event.dest_path).name
        self._log(f"Moved: {src_name} -> {dst_name}")
        self._create_backup(event.dest_path, "moved")


Метод _log()
python

def _log(self, message, level="INFO"):
    """
    Запись сообщения в лог-файл и вывод в консоль.
    
    Аргументы:
        message: текст сообщения
        level: уровень важности (INFO, WARNING, ERROR)
    """
    
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    log_entry = f"[{timestamp}] [{level}] {message}"
    
    # Запись в файл
    with open(self.log_file, 'a', encoding='utf-8') as f:
        f.write(log_entry + "\n")
    
    # Цветной вывод в консоль (ANSI escape codes)
    if level == "ERROR":
        print(f"\033[91m{log_entry}\033[0m")  # Красный
    elif level == "WARNING":
        print(f"\033[93m{log_entry}\033[0m")  # Жёлтый
    else:
        print(f"\033[92m{log_entry}\033[0m")  # Зелёный



---

# 📖 **СТРАНИЦА 4: main.py — Запуск и управление**

```markdown
# Модуль main.py
## Точка входа и управление жизненным циклом

---

## 1. Назначение модуля

Модуль отвечает за:
- Получение и валидацию пути наблюдения
- Инициализацию компонентов системы
- Запуск и остановку Observer
- Обработку сигналов завершения
- Вывод статистики

---

## 2. Класс BackupWatcher

```python
class BackupWatcher:
    """
    Главный управляющий класс приложения.
    
    Атрибуты:
        watch_path (Path): директория для наблюдения
        observer (Observer): экземпляр наблюдателя Watchdog
        config (dict): конфигурация приложения
        running (bool): флаг работы основного цикла
    """
    
    def __init__(self, watch_path):
        """
        Инициализация наблюдателя.
        
        Аргументы:
            watch_path: объект Path с путём к директории наблюдения
        """
        self.watch_path = watch_path
        self.observer = None
        self.config = get_config()
        self.running = False
        
        # Регистрация обработчиков сигналов
        signal.signal(signal.SIGINT, self._signal_handler)
        signal.signal(signal.SIGTERM, self._signal_handler)


Метод start()


def start(self):
    """Запуск наблюдателя и начало мониторинга."""
    
    # 1. Вывод заголовка
    print_banner()
    print(f"Watching directory: {self.watch_path}\n")
    
    # 2. Создание обработчика
    handler = BackupHandler(
        backup_dir=self.config["backup_dir"],
        log_file=self.config["log_file"]
    )
    
    # 3. Создание наблюдателя
    self.observer = Observer()
    
    # 4. Привязка обработчика к директории
    self.observer.schedule(
        handler,
        str(self.watch_path),
        recursive=self.config["recursive"]  # Рекурсивное наблюдение
    )
    
    # 5. Запуск наблюдателя
    self.observer.start()
    self.running = True
    print("Observer started. Monitoring...")
    print("-" * 60)



Основной цикл

try:
    while self.running:
        time.sleep(1)  # Блокировка с низким потреблением CPU
except KeyboardInterrupt:
    print("\nInterrupted by user")
finally:
    self.stop()  # Гарантированная остановка

Обоснование time.sleep(1):

Минимальная нагрузка на процессор (0% в простое)

Достаточная частота проверки флага running

Мгновенная реакция на Ctrl+C

 Метод stop()
def stop(self):
    """Корректная остановка наблюдателя."""
    
    if self.observer:
        print("\nStopping observer...")
        self.observer.stop()   # Отправка сигнала остановки
        self.observer.join()   # Ожидание завершения потока
        print("Observer stopped")
    
    # Вывод статистики
    print("\n" + "=" * 60)
    print("WORK STATISTICS")
    print(f"  • Watch directory: {self.watch_path}")
    print(f"  • Backup directory: {self.config['backup_dir']}/")
    print(f"  • Log file: {self.config['backup_dir']}/{self.config['log_file']}")
    print("=" * 60)
    print("\nProgram terminated. All backups saved.")


Функция main()

def main():
    """Точка входа в приложение."""
    
    # 1. Получение пути из аргументов командной строки
    if len(sys.argv) > 1:
        watch_path_str = sys.argv[1]
    else:
        watch_path_str = "."  # Текущая директория по умолчанию
    
    # 2. Валидация пути
    watch_path = validate_path(watch_path_str)
    if not watch_path:
        print("\nUsage:")
        print("  python -m src.main /path/to/watch")
        print("  python -m src.main  (watches current directory)")
        sys.exit(1)
    
    # 3. Запуск приложения
    watcher = BackupWatcher(watch_path)
    watcher.start()

Способы запуска

# Запуск с указанием конкретной директории
python -m src.main ./lab_works

# Запуск с отслеживанием текущей директории
python -m src.main

# Запуск через скрипт-обёртку
python run.py ./lab_works

# Windows: запуск двойным кликом
start.bat


---

# 📖 **СТРАНИЦА 5: utils.py — Вспомогательные функции**

```markdown
# Модуль utils.py
## Вспомогательные функции общего назначения

---

## 1. Назначение модуля

Модуль содержит функции, не связанные напрямую с мониторингом файловой системы, 
но необходимые для работы приложения:
- Проверка и нормализация путей
- Вывод информационного заголовка
- (Потенциально) форматирование данных, работа с датой и временем

---

## 2. Функция validate_path()

```python
def validate_path(path_str):
    """
    Проверяет существование пути и является ли он директорией.
    
    Аргументы:
        path_str: строка с путём (может содержать ~, ., ..)
    
    Возвращает:
        Path объект, если путь существует и является директорией
        None в противном случае
    
    Примеры:
        >>> validate_path(".")
        WindowsPath('C:/Users/Admin/project')
        
        >>> validate_path("~/Documents")
        WindowsPath('C:/Users/Admin/Documents')
        
        >>> validate_path("not_exists.txt")
        Error: Path 'C:/.../not_exists.txt' does not exist
        None
    """
    
    try:
        # 1. Создание Path объекта
        path = Path(path_str)
        
        # 2. Разрешение специальных символов
        path = path.expanduser()  # Преобразует ~ в полный путь
        path = path.resolve()     # Преобразует . и .. в абсолютный путь
        
        # 3. Проверка существования
        if not path.exists():
            print(f"Error: Path '{path}' does not exist")
            return None
        
        # 4. Проверка типа
        if not path.is_dir():
            print(f"Error: '{path}' is not a directory")
            return None
        
        return path
        
    except Exception as e:
        print(f"Error processing path '{path_str}': {e}")
        return None





Преимущества выделения утилит в отдельный модуль
Отсутствие дублирования кода

Валидация пути вызывается из main.py

При необходимости расширения функциональности изменения вносятся в одном файле

Упрощение тестирования

Каждая функция тестируется изолированно

Не требуется запуск всего приложения

Повышение читаемости

Имена функций явно описывают выполняемые действия

Основной код не загромождён деталями реализации

Переиспользование

Модуль может быть скопирован в другие проекты

Функции не привязаны к специфике Watchdog


---

# 📖 **СТРАНИЦА 6: config.py — Конфигурация**

```markdown
# Модуль config.py
## Централизованное хранение настроек приложения

---

## 1. Назначение модуля

Модуль содержит все настройки приложения в едином словаре.
Это обеспечивает:
- Единую точку изменения параметров
- Отсутствие "размазанных" по коду констант
- Возможность расширения (чтение из JSON, переменные окружения)

---

## 2. Словарь DEFAULT_CONFIG

```python
DEFAULT_CONFIG = {
    # ─────────────────────────────────────────────────────
    # 1. НАСТРОЙКИ ФИЛЬТРАЦИИ ФАЙЛОВ
    # ─────────────────────────────────────────────────────
    
    # Шаблоны имён файлов для отслеживания
    "patterns": [
        "*.py",        # Python скрипты
        "*.txt",       # Текстовые файлы
        "*.ipynb",     # Jupyter notebooks
        "*.md",        # Markdown документация
        "*.cpp",       # C++ исходники
        "*.h"          # C++ заголовочные файлы
    ],
    
    # Шаблоны имён файлов для игнорирования
    "ignore_patterns": [
        "~*",          # Временные файлы редакторов
        "*.tmp",       # Временные файлы
        "*.temp",      # Временные файлы
        "*.bak",       # Резервные копии
        ".git/*",      # Git директория
        "__pycache__/*"  # Кэш Python
    ],
    
    # Игнорировать события от директорий
    "ignore_directories": True,
    
    # Регистрочувствительность при сравнении имён
    "case_sensitive": False,  # False = FILE.txt и file.txt эквивалентны
    
    # ─────────────────────────────────────────────────────
    # 2. НАСТРОЙКИ ХРАНЕНИЯ
    # ─────────────────────────────────────────────────────
    
    # Директория для резервных копий
    "backup_dir": "backup",
    
    # Имя файла лога (сохраняется внутри backup_dir)
    "log_file": "backup_log.txt",
    
    # ─────────────────────────────────────────────────────
    # 3. НАСТРОЙКИ НАБЛЮДЕНИЯ
    # ─────────────────────────────────────────────────────
    
    # Рекурсивное наблюдение (следить за вложенными папками)
    "recursive": True,
}