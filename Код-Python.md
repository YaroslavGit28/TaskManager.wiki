# **Документация к Process Monitor (Python + DLL)**

## **1. Обзор приложения**
Монитор процессов с графическим интерфейсом на Python, взаимодействующий с DLL-библиотекой (`ProcessMonitor.dll`) для получения системной информации. Основные возможности:

- Отображение списка процессов с детальной информацией
- Управление приоритетами процессов
- Завершение процессов
- Просмотр потоков процесса
- Запуск новых процессов
- Автоматическое обновление данных

## **2. Структура проекта**

### **Основные компоненты**
1. **ProcessMonitor.dll** - Native DLL с функциями мониторинга
2. **Python-скрипт** - GUI интерфейс на Tkinter

### **Зависимости**
```python
import ctypes  # Для работы с DLL
import tkinter as tk  # Графический интерфейс
from tkinter import ttk  # Стилизованные виджеты
import logging  # Логирование
```

## **3. Ключевые классы и функции**

### **Класс ProcessInfo**
Структура для хранения информации о процессе:
```python
class ProcessInfo(ctypes.Structure):
    _fields_ = [
        ("pid", ctypes.c_ulong),  # ID процесса
        ("name", ctypes.c_wchar * 260),  # Имя процесса
        ("cpuUsage", ctypes.c_double),  # Загрузка CPU (%)
        # ... другие поля
    ]
```

### **Класс ThreadInfo**
Структура для информации о потоках:
```python
class ThreadInfo(ctypes.Structure):
    _fields_ = [
        ("threadId", ctypes.c_ulong),  # ID потока
        ("processId", ctypes.c_ulong),  # ID родительского процесса
        # ... другие поля
    ]
```

### **Класс ProcessMonitor**
Основной класс для работы с DLL:

#### **Методы:**
- `get_processes()` - Получает список процессов
- `get_threads(pid)` - Получает потоки указанного процесса
- `terminate_process(pid)` - Завершает процесс
- `set_priority(pid, priority)` - Устанавливает приоритет

### **Класс ProcessMonitorApp**
Графический интерфейс на Tkinter:

#### **Основные элементы:**
- Таблица процессов (`ttk.Treeview`)
- Кнопки управления
- Контекстное меню
- Статус-бар

#### **Функциональность:**
- Сортировка по колонкам
- Цветовое выделение типов процессов
- Диалоги изменения приоритета
- Окно просмотра потоков

## **4. Особенности реализации**

### **Работа с DLL**
```python
# Загрузка DLL
pm = ctypes.WinDLL("ProcessMonitor.dll")

# Настройка функций
pm.PM_GetProcesses.restype = None
pm.PM_GetProcesses.argtypes = [ctypes.POINTER(ProcessInfo), ctypes.POINTER(ctypes.c_int)]
```

### **Автоматическое обновление**
```python
def update_process_list(self):
    # ... логика обновления
    self.root.after(1000, self.update_process_list)  # Обновление каждую секунду
```

### **Безопасное завершение**
```python
def on_closing():
    app.cleanup()  # Освобождение ресурсов DLL
    root.destroy()
```

## **5. Инструкция по запуску**

1. Скопируйте `ProcessMonitor.dll` в:
   - Папку с программой
   - Или в `ProcessMonitorDLL`
   - Или в родительскую папку

2. Запустите с правами администратора:
```bash
python process_monitor.py
```

## **6. Лицензия**
MIT License - свободное использование и модификация.