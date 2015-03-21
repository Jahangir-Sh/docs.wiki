> **QEYD**: Bu yazı, tranzaksiyaların mahiyyəti, iş prinsipi barədə deyil, Django-nun verilənlər bazasının 
> tranzaksiyalarına yanaşması ilə bağlı bir neçə qeydi əks etdirir.

Django-nun verilənlər bazasına (bundan sonra VB) sorğuları standart halda dərhal icra olunur. Lakin elə tapşırıq ola bilər ki, işin hər hansı hissəsində xəta baş verərsə hər hansı intervaldakı dəyişikliklər ləğv olunsun. Adətən veb əsaslı proqramlarda tranzaksiyanın başlamasını sorğunun başlaması ilə eyni götürmək daha rahat olur. Bununla bağlı şərti olaraq 2 hal mövcuddur.
* Əksər sorğuların tranzaksiya dəstəyi
* Bir neçə sorğunun tranzaksiya dəstəyi

##### Əksər sorğuların tranzaksiya dəstəyi
 Əgər Django proyektin əksər sorğuları yuxarıdakı qaydada tranzaksiya nəzərə alınaraq yerinə yetirilməlidirsə `settings.py` faylında VB tənzimləmələrində `ATOMIC_REQUESTS` açarının qiymətini `True` vermək lazımdır.
```py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'mydatabase',
        'USER': 'mydatabaseuser',
        'PASSWORD': 'mypassword',
        'HOST': '127.0.0.1',
        'PORT': '5432',
        'ATOMIC_REQUESTS': True,
    }
}
```

Bu halda bütün sorğular tranzaksiya başladacaq, `view`da heç bir xəta baş verməzsə dəyişikliklər tətbiq ediləcəkdir.

Bu halda hər hansı `view`da soruğunu birbaşa (tranzaksiyadan xaric) icra olunması lazım olarsa onu `transaction` modulundakı `non_atomic_requests` dekoratoru ilə nişanlamaq lazımdır.
```py
from django.db import transaction
from django.http import HttpResponse

@transaction.non_atomic_requests
def test_view(request):
    # Buradakı sorğular tranzaksiyasız icra olunacaq
    return HttpResponse("Transaksiyasiz")
```

##### Bir neçə sorğunun tranzaksiya dəstəyi
Yalnız bir neçə sorğunun tranzaksiya daxilində icra olunması üçün uyğun `view`ları `transaction` modulundakı `atomic` dekoratoru ilə nişanlamaq lazımdır.
```py
from django.db import transaction
from django.http import HttpResponse

@transaction.atomic
def test_view(request):
    # Buradakı sorğular tranzaksiya daxilində icra olunacaq
    return HttpResponse("Transaksiyali")
```

Əgər CBV istifadə edilirsə sinfin uyğun metodunu `atomic` dekoratoru ilə nişanlamaq lazımdır.
```py
from django.db import transaction
from django.http import HttpResponse
from django.views.generic import View

class TestView(View):
    @transaction.atomic
    def post(self, request):
        # Buradakı sorğular tranzaksiya daxilində icra olunacaq
        return HttpResponse("Transaksiyali")
```
Ümid edirəm yazı faydalı olacaqdır. Uğurlar !
