# Модуль handlers.py
## Реализация обработчика событий файловой системы

```python
import time
import shutil
from datetime import datetime
from pathlib import Path
from watchdog.events import PatternMatchingEventHandler

class BackupHandler(PatternMatchingEventHandler):
    """
    Обработчик событий файловой системы с фильтрацией по шаблонам имён.
    Наследует PatternMatchingEventHandler для автоматической фильтрации событий.
    
    Атрибуты:
        backup_dir (Path): директория для хранения резервных копий
        log_file (Path): путь к файлу журнала операций
    """
    
    def __init__(self, backup_dir="backup", log_file="backup_log.txt"):
        """
        Инициализация обработчика.
        
        Аргументы:
            backup_dir: имя директории для резервных копий
            log_file: имя файла журнала (сохраняется внутри backup_dir)
        """
        
        patterns = [
            "*.py",      # Python скрипты
            "*.txt",     # Текстовые файлы
            "*.ipynb",   # Jupyter notebooks
            "*.md",      # Markdown документация
            "*.cpp",     # C++ исходники
            "*.h"        # C++ заголовочные файлы
        ]
        
        ignore_patterns = [
            "~*",           # Временные файлы редакторов
            "*.tmp",        # Временные файлы
            "*.temp",       # Временные файлы
            "*.bak",        # Резервные копии
            ".git/*",       # Git директория
            "__pycache__/*" # Кэш Python
        ]
        
        super().__init__(
            patterns=patterns,
            ignore_patterns=ignore_patterns,
            ignore_directories=True,
            case_sensitive=False
        )
        
        self.backup_dir = Path(backup_dir)
        self.backup_dir.mkdir(exist_ok=True)
        self.log_file = self.backup_dir / log_file
        self._init_log()
    
    def _init_log(self):
        """Инициализация файла журнала с заголовком сессии."""
        with open(self.log_file, 'a', encoding='utf-8') as f:
            f.write("=" * 60 + "\n")
            f.write(f"BACKUP SESSION STARTED: {datetime.now()}\n")
            f.write("=" * 60 + "\n\n")
    
    def _log(self, message, level="INFO"):
        """Запись сообщения в лог-файл и вывод в консоль с цветовым кодом."""
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        log_entry = f"[{timestamp}] [{level}] {message}"
        
        with open(self.log_file, 'a', encoding='utf-8') as f:
            f.write(log_entry + "\n")
        
        if level == "ERROR":
            print(f"\033[91m{log_entry}\033[0m")
        elif level == "WARNING":
            print(f"\033[93m{log_entry}\033[0m")
        else:
            print(f"\033[92m{log_entry}\033[0m")
    
    def _create_backup(self, src_path, reason="modified"):
        """
        Создаёт резервную копию файла с временной меткой в имени.
        
        Аргументы:
            src_path: путь к исходному файлу
            reason: причина создания копии (для лога)
        """
        src = Path(src_path)
        if not src.exists():
            self._log(f"File not found: {src.name}", "WARNING")
            return
        
        timestamp = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
        backup_name = f"{timestamp}_{src.name}"
        backup_path = self.backup_dir / backup_name
        
        try:
            shutil.copy2(src, backup_path)
            size_kb = src.stat().st_size / 1024
            self._log(f"{src.name} -> {backup_name} ({size_kb:.1f} KB)")
        except PermissionError:
            self._log(f"Permission denied: {src.name}", "ERROR")
        except Exception as e:
            self._log(f"Copy failed: {src.name} - {str(e)}", "ERROR")
    
    def on_created(self, event):
        """Вызывается при создании файла."""
        if not event.is_directory:
            time.sleep(0.2)
            self._create_backup(event.src_path, "created")
    
    def on_modified(self, event):
        """Вызывается при изменении файла."""
        if not event.is_directory:
            time.sleep(0.3)
            self._create_backup(event.src_path, "modified")
    
    def on_deleted(self, event):
        """Вызывается при удалении файла."""
        if not event.is_directory:
            self._log(f"Deleted: {Path(event.src_path).name}", "WARNING")
    
    def on_moved(self, event):
        """Вызывается при перемещении или переименовании файла."""
        if not event.is_directory:
            src_name = Path(event.src_path).name
            dst_name = Path(event.dest_path).name
            self._log(f"Moved: {src_name} -> {dst_name}")
            self._create_backup(event.dest_path, "moved")