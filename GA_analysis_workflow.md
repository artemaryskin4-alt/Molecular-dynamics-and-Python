### GA analysis workflow (single-parameter GA)
Пошаговая инструкция по анализу одного запуска генетического алгоритма (single-parameter GA)
и сведению результатов по нескольким запускам.

Пути и имена приведены для WSL:
`/mnt/c/Users/User/Desktop/Магистратура/ВКР`
---

## 0. Подготовительные шаги
1. Скачать архив с результатами запуска в любую папку. В нашем случае это `Archieves/runN_analysis.zip`
(внутри `logout_chunk*` и `computed_proteins_chunk*`).
2. Скачать архив со скриптами для анализа `ga_analysis_scripts.zip` (можно также в папку Archieves).
Внутри папки скрипты `analyze_ga_single.py`, `ga_epistasis.py`, `ga_lib.py`, `ga_positions.py`,
   `plot_pareto.py`, `classify_mutations_2obj.py`, `compare_top_obj1.py`,
   `analyze_ga_nsga2.py`)
3. Настроить Python-окружение: `ga_analysis_env/` с `numpy`, `pandas`, `matplotlib`, `openpyxl`.
---

## 1. Подготовить рабочую директорию
- cd "/mnt/c/Users/User/Desktop/Магистратура/ВКР"
- mkdir -p GA_runs

## 2. Распаковать архивы
- cd GA_runs
- unzip -o "../Archieves/runN_analysis.zip" -d runN
- ls -lh runN
- unzip -o `../Archieves/ga_analysis_scripts.zip` # Чтобы избежать дублирования папок, флаг -d можно не указывать
- Ожидаемо: `runN/runN_analysis/` с `logout_chunk1..6` и `computed_proteins_chunk1..6`.
- Если внутри одна папка — работать с ней.

## 3. Активировать окружение
- cd "/mnt/c/Users/User/Desktop/Магистратура/ВКР"
- source `ga_analysis_env/bin/activate`
python -c "import numpy, pandas, matplotlib, openpyxl; print('ok')"

## 4. Определить параметры для анализа
1. --target — целевое значение дескриптора. Смотрим первую строку logout_chunk1:
# пример: [chunk1] START. Target=0.0...
2. --offset — сдвиг нумерации позиций. Смотрим Variable positions во второй строке:
head -2 `runN/runN_analysis/logout_chunk1`

Далее нужно сравнить с канонической нумерацией (19, 93, 218, 56). Если в логах они уже такие — --offset 0;
если на 7 меньше (12, 86, 211, 49) — --offset 7.

## 5. Основной анализ
- cd GA_runs/runN/runN_analysis
- SCRIPTS="/mnt/c/Users/User/Desktop/Магистратура/ВКР/ga_analysis_scripts"
- python "$SCRIPTS/analyze_ga_single.py" \
-    --dir . \
-    --target 0.0 \
-    --offset 0 \
-    --out single_analysis

Выходные файлы single_analysis/:
| Файл | Содержимое |
|---|---|
| `qc.txt` | QC: log files, population rows, unique genotypes, repeated-log factor, substitutions retained, ridge R2, high-confidence substitutions, per-run summary |
| `substitution_effects.csv` | полная таблица эффектов замен |
| `position_ranked_mutations.csv` | замены, сгруппированные по позициям |
| `high_confidence_beneficial_substitutions.csv` | замены, прошедшие high-confidence фильтры |
| `final_generation_mutation_sets.csv` | наборы мутаций из финальных поколений |
| `all_computed_proteins_sorted.csv` | все белки, отсортированные по значению |
| `all_mutation_sets_sorted.csv` | все наборы мутаций, отсортированные |
| `convergence_plot.png` | график сходимости |
| `position_effects.png` | график сильнейших позиций |

## 6.  Проверить QC
cat single_analysis/qc.txt

Смотреть:
- `log files` = 6 (по числу chunk);
- `logged population rows` — тысячи;
- `unique genotypes` — тысячи;
- `repeated-log factor` — обычно 2–12x;
- `substitutions retained` — сотни;
- `ridge R2` — обычно 0.9+ (если ~0.5 — запуск аномальный, как run4);
- `high-confidence substitutions` — десятки;
- `per-run summary` — `best_value` близко к 0 (при target=0).

## 7. Эпистаз
python "$SCRIPTS/ga_epistasis.py" \
    --dir . \
    --nobj 1 \
    --target 0.0 \
    --offset 0 \
    --out single_epistasis

Выходные файлы `single_epistasis/`:

| Файл | Содержимое |
|---|---|
| `pairs_obj1.csv` | синергичные пары (sub_A, sub_B, n_both, n_A_only, n_B_only, eff_A, eff_B, eff_AB, eps, ci_lo, ci_hi, n_runs, only_together, best_obj) |
| `triples_obj1.csv` | тройки, превосходящие внутренние пары |
| `raw_group_means_obj1.csv` | валидация по сырым группам |
| `qc.txt` | additive ridge R2, число пар/троек |

Проверить:

- cat single_epistasis/qc.txt
- head -20 single_epistasis/pairs_obj1.csv
- head -20 single_epistasis/triples_obj1.csv

## 8. (Опционально) Топ-мутации

- head -30 single_analysis/high_confidence_beneficial_substitutions.csv
- head -20 single_analysis/position_ranked_mutations.csv

## 9. Повторить для всех запусков

cd "/mnt/c/Users/User/Desktop/Магистратура/ВКР/GA_runs"
SCRIPTS="/mnt/c/Users/User/Desktop/Магистратура/ВКР/ga_analysis_scripts"
for r in run1 run2 run3 run4 run5 run7; do
    echo "=== $r ==="
    unzip -o "../Archieves/${r}_analysis.zip" -d "$r"
    cd "$r/${r}_analysis"
    python "$SCRIPTS/analyze_ga_single.py" --dir . --target 0.0 --offset 0 --out single_analysis
    python "$SCRIPTS/ga_epistasis.py" --dir . --nobj 1 --target 0.0 --offset 0 --out single_epistasis
    cd ..
done

## 10. Свести в Excel

Открыть `C13C14_dihedrals_summary.xlsx`, для каждого запуска создать лист `runN`
и скопировать блоки по образцу run8:

1. QC (из `qc.txt`)
2. per-run summary (из `qc.txt`)
3. Last generations (из `final_generation_mutation_sets.csv`)
4. high_confidence_beneficial_substitutions (из CSV)
5. position_ranked_mutations (из CSV)
6. substitution_effects (из CSV)
7. pairs (из `pairs_obj1.csv`)
8. triples (из `triples_obj1.csv`)

## 11. Консенсус по запускам

- cd "/mnt/c/Users/User/Desktop/Магистратура/ВКР"
- python consensus_mutations.py \
    --xlsx "C13C14_dihedrals_summary.xlsx" \
    --out consensus

Выход:
- `consensus_by_mutation.csv` — мутация, число запусков, доля, список запусков;
- `consensus_by_position.csv` — позиция, замены с числом запусков, общее число запусков.

## 12. Проверка согласованности

Сверить с ожидаемыми числами (например, G19S 4/7, T93S 4/7, A218V 3/7, A56P 3/7).
Если расходится:
- проверить, что все листы `run*` попали в анализ (`Листы (7): [...]`);
- что число high-confidence substitutions на каждом листе совпадает с QC;
- нет ли пустых строк внутри блока `high_confidence_beneficial_substitutions`
  (парсер может остановиться).

## Шпаргалка команд

# Окружение
- cd "/mnt/c/Users/User/Desktop/Магистратура/ВКР"
- source ga_analysis_env/bin/activate
- SCRIPTS="/mnt/c/Users/User/Desktop/Магистратура/ВКР/ga_analysis_scripts"

# Распаковать
- cd GA_runs
- unzip -o "../Archieves/runN_analysis.zip" -d runN

# Параметры
head -2 runN/runN_analysis/logout_chunk1

# Основной анализ
- cd runN/runN_analysis
- python "$SCRIPTS/analyze_ga_single.py" --dir . --target 0.0 --offset 0 --out single_analysis
- cat single_analysis/qc.txt

# Эпистаз
- python "$SCRIPTS/ga_epistasis.py" --dir . --nobj 1 --target 0.0 --offset 0 --out single_epistasis
- cat single_epistasis/qc.txt
- head -20 single_epistasis/pairs_obj1.csv
- head -20 single_epistasis/triples_obj1.csv

# Консенсус (после заполнения Excel)
- cd "/mnt/c/Users/User/Desktop/Магистратура/ВКР"
- python consensus_mutations.py --xlsx "C13C14_dihedrals_summary.xlsx" --out consensus

## Частые проблемы и решения

| Проблема | Причина | Решение |
|---|---|---|
| `ModuleNotFoundError: No module named 'matplotlib'` | не активировано окружение / не установлены пакеты | `source ga_analysis_env/bin/activate`; `pip install numpy pandas matplotlib openpyxl` |
| `cd: C:/... No such file or directory` | WSL не понимает Windows-путь | использовать `/mnt/c/...` |
| `Expand-Archive: command not found` | PowerShell-команда в bash | использовать `unzip -o ... -d ...` |
| `bash: :python3: command not found` | в Vim `:!` уже выполняет команду; лишнее `:` | писать `:!python3 ...` без второго двоеточия |
| run7 читается как 10 high-confidence вместо 30 | блок в Excel обрезан / пустая строка | дополнить лист run7 из CSV, убрать пустую строку |
| `vecsub: two vectors don't have the same size` (VMD) | `atomselect` вернул несколько атомов (altloc A/B) | добавить `and altloc A` или взять первый индекс |
| `--offset` неверный | позиции в логах в другой нумерации | проверить `Variable positions` в `logout_chunk1`, сравнить с канонической |

## Что важно помнить

- `--target` берётся из первой строки `logout_chunk1` (`Target=...`).
- `--offset` определяется по `Variable positions`; в наших запусках был 0.
- `--dir .` — текущая папка с `logout_chunk*` и `computed_proteins_chunk*`.
- `--nobj 1` — для одноцелевого GA; для NSGA-II — `--nobj 2` и другие опции.
- QC — первое, что смотреть: `ridge R2`, `high-confidence substitutions`, `per-run summary`.
- run4 — аномальный (ridge R2 = 0.54), учитывать с оговоркой.
- run7 — богат на эпистаз (81 пара, 126 троек), интерпретировать осторожно. 

