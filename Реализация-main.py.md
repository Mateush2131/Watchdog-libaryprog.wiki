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


Класс BackupWatcher
Конструктор init
Параметры:

watch_path — объект Path с путём к директории наблюдения

Действия:

Сохранение пути наблюдения в [self.watch](https://self.watch/)_path

Инициализация self.observer = None

Загрузка конфигурации через get_config()

Установка флага self.running = False

Регистрация обработчиков сигналов SIGINT и SIGTERM

Сигналы:

SIGINT — отправляется при нажатии Ctrl+C

SIGTERM — отправляется при завершении процесса системой

Метод _signal_handler
Назначение: Обработчик сигналов завершения процесса.

Параметры:

signum — номер полученного сигнала

frame — текущий стек вызовов (не используется)

Действия:

Вывод сообщения о получении сигнала

Установка self.running = False для выхода из основного цикла

Метод start
Назначение: Запуск наблюдателя и начало мониторинга.

Последовательность действий:

Вывод заголовка

Вызов print_banner() из utils.py

Вывод пути наблюдаемой директории

Создание обработчика

Создание экземпляра BackupHandler

Передача параметров из конфигурации:

backup_dir — директория для копий

log_file — имя файла журнала

Создание и настройка Observer

Создание экземпляра Observer()

Привязка обработчика к директории через schedule()

Параметр recursive из конфигурации

Запуск наблюдателя

Запуск observer.start() в отдельном потоке

Установка self.running = True

Вывод сообщения о запуске

Основной цикл

python
while self.running:
    time.sleep(1)
Блокировка с низким потреблением CPU

Проверка флага running каждую секунду

Обработка исключений

Перехват KeyboardInterrupt (Ctrl+C)

Гарантированный вызов self.stop() в блоке finally

Метод stop
Назначение: Корректная остановка наблюдателя.

Последовательность действий:

Остановка Observer

Проверка существования self.observer

Вызов observer.stop() — отправка сигнала остановки

Вызов observer.join() — ожидание завершения потока

Вывод статистики

text
WORK STATISTICS
  • Watch directory: /path/to/watch
  • Backup directory: backup/
  • Log file: backup/backup_log.txt
Важно: Метод stop() вызывается гарантированно даже при возникновении исключений благодаря блоку finally в методе start().

Функция main()
Обработка аргументов командной строки
Логика:

Если аргументы присутствуют (sys.argv[1]) — используется как путь наблюдения

Если аргументов нет — используется текущая директория (".")

Валидация пути
Действия:

Вызов validate_path() из utils.py

Передача строки пути для проверки

Возможные результаты:

Путь валиден — возвращается объект Path

Путь невалиден — возвращается None

При невалидном пути:

Вывод сообщения об использовании

Выход из программы с кодом 1

Запуск приложения
Действия:

Создание экземпляра BackupWatcher

Передача валидированного пути

Вызов метода start()

Точка входа
python
if __name__ == "__main__":
    main()
Назначение: Обеспечивает выполнение функции main() только при прямом запуске скрипта, а не при импорте модуля.

Способы запуска
bash
# Запуск с указанием конкретной директории
python -m src.main ./lab_works

# Запуск с отслеживанием текущей директории
python -m src.main

# Запуск через скрипт-обёртку run.py
python run.py ./lab_works

# Windows: запуск двойным кликом через start.bat
start.bat
Поток выполнения программы
Инициализация

Парсинг аргументов командной строки

Валидация пути наблюдения

Загрузка конфигурации

Создание экземпляра BackupWatcher

Запуск

Вывод информационного баннера

Создание BackupHandler

Создание и настройка Observer

Запуск Observer в отдельном потоке

Мониторинг

Вход в основной цикл ожидания

Observer получает события от файловой системы

Обработчик создаёт резервные копии

Завершение

Пользователь нажимает Ctrl+C

Обработчик сигнала устанавливает running = False

Выход из основного цикла

Вызов stop() для корректной остановки

Вывод статистики работы