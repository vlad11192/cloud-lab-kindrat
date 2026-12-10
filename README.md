# Аналіз сесій користувачів мобільного застосунку

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vlad11192/cloud-lab-kindrat/blob/main/notebooks/lab_analysis.ipynb)

## Опис проєкту
Навчальний проєкт лабораторної роботи 11 «Gemini Notebook, Google Colab і GitHub» (варіант 5).
Аналіз тривалості сесій користувачів мобільного застосунку за платформами на Python (pandas, matplotlib) у Google Colab.

**Мета:** опанувати роботу з AI-джерелами (NotebookLM / Gemini), аналіз даних у Colab та ведення проєкту на GitHub.

## Структура репозиторію
- `notebooks/` — notebook з аналізом (`lab_analysis.ipynb`)
- `data/` — навчальний набір даних `mobile_users.csv`
- `docs/` — діаграми та документи

## Як запустити
1. Натисніть кнопку **Open in Colab** вгорі.
2. Виконайте **Runtime → Run all**.
3. Дані завантажуються автоматично за raw URL із папки `data/`.

## Дані
Набір **вигаданий (синтетичний)**, без персональних даних: 40 записів, 5 стовпців:
`user_id`, `platform` (Android / iOS / Web), `session_min` (тривалість сесії, хв),
`screens_viewed` (переглянуто екранів), `country`.

## Результати
![Середня тривалість сесії за платформами](docs/chart.png)

| Платформа | Користувачів | Середня сесія, хв | Медіана, хв |
|---|---|---|---|
| iOS | 14 | 18.1 | 17.3 |
| Android | 16 | 15.2 | 14.7 |
| Web | 10 | 7.9 | 5.8 |

- Найдовші сесії — на iOS, найкоротші — у Web (удвічі коротші за мобільні).
- Тривалість сесії сильно пов'язана з кількістю переглянутих екранів (r ≈ 0.90).

![Тривалість сесії та кількість екранів](docs/scatter.png)

## Автор
Кіндрат Влад, група ІС2501
