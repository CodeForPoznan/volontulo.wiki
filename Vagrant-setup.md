**Setup and connect to vagrant**

go into volontulo directory and run:
```
vagrant up
vagrant ssh
```

**How to run application on your vagrant environment**
```
vagrant ssh
cd volontulo
python3 manage.py runserver 0.0.0.0:8000 --settings=volontulo_org.settings.dev_vagrant
```

In browser type:
```
localhost:8000
```
