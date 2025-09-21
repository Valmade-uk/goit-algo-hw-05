# goit-algo-hw-05

Домашнє завдання до теми 5 “Алгоритми пошуку”.

## Структура
```
goit-algo-hw-05/
├─ algorithms.py
├─ benchmark.py
├─ data/
│  ├─ article1.txt
│  └─ article2.txt
├─ report_template.md
└─ README.md
```

## Виконання
1. Запустіть бенчмарк:
   ```bash
   python benchmark.py --files data/article1.txt data/article2.txt --repeat 7 --number 500
   ```
   Або вкажіть власні підрядки:
   ```bash
   python benchmark.py --files data/article1.txt data/article2.txt --exist "приклад" --miss "неіснуючий_рядок"
   ```
2. Результати будуть збережені у `results.json`. На основі них заповнюється `report_template.md` і додаються висновки.
