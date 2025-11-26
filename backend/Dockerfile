FROM python:3.9

WORKDIR /app

# تحديث pip أولاً
RUN pip install --upgrade pip

# نسخ ملف المتطلبات أولاً (لتحسين caching)
COPY requirements.txt .

# تثبيت الحزم مع إصلاح الاعتماديات
RUN pip install --no-cache-dir -r requirements.txt --trusted-host pypi.org --trusted-host pypi.python.org --trusted-host files.pythonhosted.org

# نسخ باقي الكود
COPY . .

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]