# Предсказание популярности рецептов Food.com

- **Классификация** определяет, станет ли рецепт популярным.
- **Регрессия** оценивает число отзывов.
- **Прогноз** прогноз по своим данным

## Данные

Источник — [Food Recipes на Hugging Face](https://huggingface.co/datasets/untitledwebsite123/food-recipes). 

```text
.
├── Data/
│   └── recipes.csv
├── Food_ML.ipynb
├── README.md
└── requirements.txt
```


## Запуск


**Linux и macOS**

```bash
python3.14 -m venv venv
source venv/bin/activate
```

**Windows PowerShell**

```powershell
py -3.14 -m venv venv
.\venv\Scripts\Activate.ps1
```

УСтановка зависимостей

```bash
python -m pip install -r requirements.txt
```

Далее выбор ядра и запуск


## Прогноз для своего блюда

После полного запуска в VS Code измените последнюю ячейку и выполните её ещё раз.

```python
predict_recipe(
    ["rice", "eggs", "soy sauce", "green onions"],
    year=2007,
    Calories=380,
    ProteinContent=12,
    FatContent=11,
    CarbohydrateContent=57,
    SugarContent=2,
    CookTime=15,
    PrepTime=5,
    TotalTime=20,
    RecipeServings=2
)
```

Функция выводит класс популярности, оценку числа отзывов по модели с признаками блюда и медиану для выбранного года.
