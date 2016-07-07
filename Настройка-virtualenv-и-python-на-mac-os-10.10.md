1. Узнаем где установлен нужный нам Питон (например, нам нужен 3.4), который будет дефолтным в виртуальной среде.
```
im:~ ivan$ type -a python
python is /usr/bin/python
im:~ ivan$ type -a python3.4
python3.4 is /usr/local/bin/python3.4
```

2. Создаем виртуальное окружение
Пусть виртуальное окружение будет в папке /Users/ivan/Desktop/virt_envs/05

`im:~ ivan$ virtualenv -p /usr/local/bin/python3.4 /Users/ivan/Desktop/virt_envs/05`

Вывод:
```
Running virtualenv with interpreter /usr/local/bin/python3.4
Using base prefix '/usr/local/Cellar/python3/3.4.2_1/Frameworks/Python.framework/Versions/3.4'
New python executable in /Users/ivan/Desktop/virt_envs/05/bin/python3.4
Also creating executable in /Users/ivan/Desktop/virt_envs/05/bin/python
Installing setuptools, pip...done.
```

3.
Активизация виртуального окружения:

`im:~ ivan$ source /Users/ivan/Desktop/virt_envs/05/bin/activate`

4.
Установка django (только для версии 1.7.хх и чистой виртуальной среды)
см. https://docs.djangoproject.com/en/1.7/intro/install/

`pip install Django==1.7.11`

Проверка:

```
python
>>> import django
>>> print(django.get_version())
1.7.11
>>>
```

Подробнее про virtualenv:
http://docs.python-guide.org/en/latest/dev/virtualenvs/