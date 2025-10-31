Проект "Гостиница"
Django-приложение для управления бронированием номеров в гостинице. Проект включает в себя систему учета гостей, бронирования номеров, оказания дополнительных услуг и управления оснащением номеров.

Начало работы
Эти инструкции предоставят вам копию проекта и помогут запустить на вашем локальном компьютере для разработки и тестирования.

Необходимые условия
Что нужно для установки программного обеспечения и как его установить
Python 3.8 или выше
PostgreSQL 12 или выше
DBeaver (для просмотра базы данных)
Git (для клонирования репозитория)

Установка
Пошаговая серия примеров, которые говорят, что вы должны запустить

Клонируйте репозиторий проекта

git clone https://github.com/ArturStar2/hotel.git
cd hotel_business

Создайте виртуальное окружение и активируйте его

python -m venv venv
# Для Windows:
venv\Scripts\activate
# Для Linux/Mac:
source venv/bin/activate

pip install django
pip install psycopg2-binary

Настройте базу данных PostgreSQL в файле settings.py

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'hotel',
        'USER': 'postgres',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

Выполните миграции базы данных

python manage.py makemigrations
python manage.py migrate

python manage.py runserver

Авторы
Arthur - Initial work - ArturStar2