## PyCharm Django Console
PyCharm 4 Community Edition IDE-də Professional Edition-dan fərqli olaraq ayrıca Django console yoxdur. Terminaldan daha funksional Python console-u Django üçün də istifadə etmək üçün bir neçə əmr kifayətdir.
```py
>>> import os
>>> import django
>>> os.environ.setdefault("DJANGO_SETTINGS_MODULE", "<proyektin settings.py moduluna yol>")
>>> django.setup()
```