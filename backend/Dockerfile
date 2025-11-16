FROM python:3.11-slim

WORKDIR /app

# Копируем requirements и устанавливаем зависимости
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# Копируем код приложения
COPY backend.py ./

# Открываем порт
EXPOSE 3001

# Запускаем приложение
CMD ["python", "backend.py"]

