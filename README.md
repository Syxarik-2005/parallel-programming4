# ⚡ Лабораторная работа №4: Атомарные операции и Spin-lock (`std::atomic`)

<div align="center">

![C++11](https://img.shields.io/badge/C%2B%2B-11-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Atomic](https://img.shields.io/badge/std%3A%3Aatomic-Lock--Free-FF6F00?style=for-the-badge)
![BSU](https://img.shields.io/badge/ВГУ-ПММ-0055A5?style=for-the-badge)

*Защита разделяемых данных от условий гонки (Race Condition) с помощью атомарных операций без тяжелоловесных системных вызовов.*

</div>

---

## 📌 Описание проекта
Четвертая лабораторная работа по дисциплине **"Параллельное программирование"** (ПММ ВГУ). Демонстрирует организацию синхронизации потоков на уровне процессорных инструкций.

---

## 🎯 Использованные механизмы синхронизации

1. **`std::atomic<int>`:**
   - Обеспечивает потокбезопасное изменение общего счетчика `global_count`.
   - Использование методов `.store()`, `.load()` и неявных атомарных операций аккумуляции (`global_count += local_count`).
2. **Spin-lock с `std::atomic_flag`:**
   - Реализация спинлока (активного ожидания) с использованием методик `test_and_set()` и `clear()`.

---

## 💻 Пример работы программы

```text
--- Non-parallel ---
Result: 13

--- Parallel (spin-lock with atomic_flag / atomic accumulator) ---
Aggregated result: 13

================================
Final comparison:
Non-parallel result = 13
Parallel result     = 13
================================
```

---

<div align="center">
  <sub>Разработано в рамках курса "Параллельное программирование" на факультете ПММ ВГУ.</sub>
</div>
