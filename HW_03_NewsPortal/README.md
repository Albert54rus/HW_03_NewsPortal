# News Portal — HW-03 / Модуль 18

В проекте сделано:

- страница `/news/` со списком всех новостей;
- отдельная страница `/news/<id новости>`;
- новости выводятся от новых к старым;
- на странице списка есть заголовок, дата публикации и первые 20 символов текста;
- на детальной странице есть заголовок, дата и полный текст;
- страницы наследуются от `templates/flatpages/default.html`;
- написан фильтр `censor` в `news/templatetags/custom_filters.py`;
- фильтр применён к заголовкам и текстам новостей.

Запуск:

```bash
python -m venv venv
venv\scripts\activate
pip install django
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

После запуска добавьте новости через админку: `/admin/`.

Фильтр `censor` сейчас заменяет слово `редиска` на `р******` или `Р******`.
