# QARA: Quantum Algorithm for Rank Aggregation

Экспериментальный репозиторий с программной реализацией и моделированием квантового алгоритма ранжирования и медианной фильтрации (**QARA**).

Все эксперименты упакованы в интерактивные блокноты Google Colab.

---

## Интерактивные блокноты (Google Colab)

| № | Эксперимент | Описание | Запуск |
| :--- | :--- | :--- | :--- |
| **1** | **Квантовые схемы QARA** | Построение квантовых схем (Qiskit), модификация для повторяющихся элементов и итеративное усиление амплитуд. | [![Open In Colab](https://google.com)](https://colab.research.google.com/github/Carinetta/QARA-by-Zakharova/blob/main/1_QARA_Main_Experiments.ipynb) |
| **2** | **Фильтрация сигналов** | Подавление импульсных выбросов в одномерном периодическом сигнале с помощью квантовой схемы QARA с референсным регистром. | [![Open In Colab](https://google.com)](https://colab.research.google.com/github/Carinetta/QARA-by-Zakharova/blob/main/2_QARA_Signal_Filtering.ipynb) |
| **3** | **Фильтрация изображений** | Сравнение классического (MF) и квантового (QF) медианных фильтров на зашумленных изображениях (окна 8, 16, 32). | [![Open In Colab](https://google.com)](https://colab.research.google.com/github/Carinetta/QARA-by-Zakharova/blob/main/3_QARA_Image_Filtering.ipynb) |

---

## Структура репозитория

* `1_QARA_Main_Experiments.ipynb` — моделирование квантовых схем на симуляторе `AerSimulator`.
* `2_QARA_Signal_Filtering.ipynb` — фильтрация выбросов одномерного сигнала.
* `3_QARA_Image_Filtering.ipynb` — симуляция фильтрации изображений с визуализацией результатов.
* `images/` — набор тестовых изображений с артефактами.
