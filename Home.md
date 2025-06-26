```markdown
# 📚 Book Recommender System

**Умная система рекомендации книг** с использованием машинного обучения и PyQt5 для пользовательского интерфейса.

## 🛠 Технологии

- **Машинное обучение**:
  - Контентная фильтрация (TF-IDF)
  - Коллаборативная фильтрация (SVD)
  - Гибридная модель
  - Кластеризация (K-Means)
  - KNN-рекомендации

- **Интерфейс**:
  - PyQt5
  - Асинхронная загрузка обложек
  - Темная тема

- **Данные**:
  - Встроенный датасет (15 популярных книг)
  - Генерация реалистичных пользовательских оценок

## ⚙️ Установка

1. Клонируйте репозиторий:
```bash
git clone https://github.com/yourusername/book-recommender.git
cd book-recommender
```

2. Установите зависимости:
```bash
pip install -r requirements.txt
```

3. Запустите приложение:
```bash
python main.py
```

## 🧠 Алгоритмы работы

### 1. Контентная фильтрация
```python
tfidf = TfidfVectorizer(stop_words=RUSSIAN_STOP_WORDS)
tfidf_matrix = tfidf.fit_transform(books['metadata'])
content_similarity = cosine_similarity(tfidf_matrix)
```
Анализирует:
- Жанры
- Авторов
- Описания книг

### 2. Коллаборативная фильтрация
```python
svd = TruncatedSVD(n_components=10)
reduced_matrix = svd.fit_transform(user_book_matrix.T)
collab_similarity = cosine_similarity(reduced_matrix)
```
Использует:
- Матрицу пользовательских оценок
- Снижение размерности (SVD)

### 3. Гибридная модель
```python
hybrid_model = 0.6*content_similarity + 0.4*collab_similarity
```
Комбинирует оба подхода для точных рекомендаций.

## 🖥 Интерфейс

Основные компоненты UI:
- Выбор книги из списка
- Настройка метода рекомендаций:
  - По содержанию
  - По оценкам пользователей
  - Гибридный (по умолчанию)
  - KNN-рекомендации
- Детальная карточка книги

![Детали книги](https://i.imgur.com/5X9v7k2.png)

## 📂 Структура проекта

```
book-recommender/
├── main.py            # Точка входа
├── ui.py              # Графический интерфейс
├── recommender.py     # Логика рекомендаций
├── models/            # Сохраненные ML-модели
├── data/              # Данные и обложки
│   ├── book_images.json
│   └── covers/        # Локальные копии обложек
├── requirements.txt   # Зависимости
└── README.md          # Документация
```

## 📈 Возможности расширения

1. **Интеграция с API**:
   - Goodreads для реальных оценок
   - Google Books для обложек

2. **Улучшение моделей**:
   - Нейросетевые embeddings
   - Учет временных факторов

3. **Дополнительные фичи**:
   - Система пользовательских рейтингов
   - Персонализированные рекомендации

