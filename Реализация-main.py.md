# Модуль main.py
## Точка входа и управление жизненным циклом

```python
import sys
import time
import signal
from pathlib import Path
from watchdog.observers import Observer
from src.handlers import BackupHandler
from src.utils import validate_path, print_banner
from src.config import get_config

class BackupWatcher:
    """
    Главный управляющий класс приложения.
    Отвечает за инициализацию, запуск и остановку наблюдателя.
    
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
        
        signal.signal(signal.SIGINT, self._signal_handler)
        signal.signal(signal.SIGTERM, self._signal_handler)
    
    def _signal_handler(self, signum, frame):
        """Обработчик сигналов завершения процесса."""
        print(f"\nReceived signal {signum}. Shutting down...")
        self.running = False
    
    def start(self):
        """Запуск наблюдателя и начало мониторинга."""
        print_banner()
        print(f"Watching directory: {self.watch_path}\n")
        
        handler = BackupHandler(
            backup_dir=self.config["backup_dir"],
            log_file=self.config["log_file"]
        )
        
        self.observer = Observer()
        self.observer.schedule(
            handler,
            str(self.watch_path),
            recursive=self.config["recursive"]
        )
        
        self.observer.start()
        self.running = True
        print("Observer started. Monitoring...")
        print("-" * 60)
        
        try:
            while self.running:
                time.sleep(1)
        except KeyboardInterrupt:
            print("\nInterrupted by user")
        finally:
            self.stop()
    
    def stop(self):
        """Корректная остановка наблюдателя."""
        if self.observer:
            print("\nStopping observer...")
            self.observer.stop()
            self.observer.join()
            print("Observer stopped")
        
        print("\n" + "=" * 60)
        print("WORK STATISTICS")
        print(f"  • Watch directory: {self.watch_path}")
        print(f"  • Backup directory: {self.config['backup_dir']}/")
        print(f"  • Log file: {self.config['backup_dir']}/{self.config['log_file']}")
        print("=" * 60)
        print("\nProgram terminated. All backups saved.")

def main():
    """Точка входа в приложение."""
    if len(sys.argv) > 1:
        watch_path_str = sys.argv[1]
    else:
        watch_path_str = "."
    
    watch_path = validate_path(watch_path_str)
    if not watch_path:
        print("\nUsage:")
        print("  python -m src.main /path/to/watch")
        print("  python -m src.main  (watches current directory)")
        sys.exit(1)
    
    watcher = BackupWatcher(watch_path)
    watcher.start()

if __name__ == "__main__":
    main()








#Класс BackupWatcher
##Конструктор init

```Принимает путь к директории наблюдения

Загружает конфигурацию через get_config()

Регистрирует обработчики сигналов SIGINT (Ctrl+C) и SIGTERM

Обработка сигналов

SIGINT — отправляется при нажатии Ctrl+C

SIGTERM — отправляется при завершении процесса системой

При получении сигнала флаг running устанавливается в False

Метод start()

Выводит информационный баннер через print_banner()

Создаёт экземпляр BackupHandler с параметрами из конфигурации

Создаёт Observer и привязывает обработчик к директории

Запускает наблюдатель в отдельном потоке

Входит в основной цикл ожидания с проверкой флага running

При возникновении исключений гарантированно вызывает stop()

Метод stop()

Проверяет существование observer

Отправляет сигнал остановки через stop()

Ожидает завершения потока через join()

Выводит статистику работы

Функция main()
Обработка аргументов командной строки

При наличии аргумента используется как путь наблюдения

Без аргумента используется текущая директория (".")

Валидация пути

Вызов validate_path() из utils.py

При невалидном пути вывод сообщения об использовании и выход с кодом 1

Запуск

Создание экземпляра BackupWatcher

Вызов метода start()

## 
---

```markdown
# Модуль utils.py
## Вспомогательные функции общего назначения

```python
from pathlib import Path

def validate_path(path_str):
    """
    Проверяет существование пути и является ли он директорией.
    
    Аргументы:
        path_str: строка с путём (может содержать ~, ., ..)
    
    Возвращает:
        Path объект, если путь существует и является директорией
        None в противном случае
    """
    try:
        path = Path(path_str)
        path = path.expanduser()
        path = path.resolve()
        
        if not path.exists():
            print(f"Error: Path '{path}' does not exist")
            return None
        
        if not path.is_dir():
            print(f"Error: '{path}' is not a directory")
            return None
        
        return path
        
    except Exception as e:
        print(f"Error processing path '{path_str}': {e}")
        return None

def print_banner():
    """
    Выводит в консоль информационный заголовок программы.
    Содержит информацию о назначении, отслеживаемых файлах и директориях.
    """
    banner = """
    ╔══════════════════════════════════════════════════╗
    ║      AUTOMATIC LABORATORY BACKUP SYSTEM         ║
    ║         Watchdog File Monitor Demo              ║
    ╚══════════════════════════════════════════════════╝
    
    Purpose: Real-time backup of academic work files
    
    Tracked file types:
      • Python (.py)       • Text (.txt, .md)
      • Jupyter (.ipynb)   • C++ (.cpp, .h)
    
    Backup directory: backup/
    Log file: backup/backup_log.txt
    
    Press Ctrl+C to stop monitoring
    """
    print(banner)

def format_file_size(size_bytes):
    """
    Форматирует размер файла в человеко-читаемый вид.
    
    Аргументы:
        size_bytes: размер в байтах
    
    Возвращает:
        str: отформатированная строка с единицами измерения
    """
    if size_bytes < 1024:
        return f"{size_bytes} B"
    elif size_bytes < 1024**2:
        return f"{size_bytes/1024:.1f} KB"
    elif size_bytes < 1024**3:
        return f"{size_bytes/1024**2:.1f} MB"
    else:
        return f"{size_bytes/1024**3:.1f} GB"

def ensure_directory(path):
    """
    Создаёт директорию, если она не существует.
    
    Аргументы:
        path: путь к директории (str или Path)
    
    Возвращает:
        Path объект созданной/существующей директории
    """
    path = Path(path)
    path.mkdir(parents=True, exist_ok=True)
    return path

def timestamp_to_str(dt=None):
    """
    Форматирует timestamp в строку для имени файла.
    
    Аргументы:
        dt: объект datetime (по умолчанию - текущее время)
    
    Возвращает:
        str: строка вида YYYY-MM-DD_HH-MM-SS
    """
    if dt is None:
        from datetime import datetime
        dt = datetime.now()
    return dt.strftime("%Y-%m-%d_%H-%M-%S")