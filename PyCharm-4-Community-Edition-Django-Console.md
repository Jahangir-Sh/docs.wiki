## PyCharm Django Console
Django`nun settings.py tənzimləmələri ilə bağlı əmrlərini interaktiv şəkildə icra etmək üçün terminalda
```sh
python manage.py shell
```
əmrindən istifadə etmək lazımdır. İşləməsi üçün əlavə işə ehtiyac olmasa da rahat deyil. PyCharm 4-dən sonra nisbətən daha rahat Python Console imkanı əlavə edilmişdir. Bunun Django üçün də işləməsi üçün aşağıdakı kimi bir neçə düzəliş etmək lazımdır.
* `File > Settings > Build, Execution, Deployment > Console > Python Console` menyusuna daxil olun.
* `Environment variables` sətrinin sonundakı düyməyə vurun.
* Açılan pəncərədə `Name` sütununa `DJANGO_SETTINGS_MODULE`, `Value` sütununa isə proyektin `settings.py` faylını göstərmək lazımdır. Məsələn `test_proj.settings`
* Eyni bölmədəki `Starting script` sahəsinin sonuna aşağıdakı kodu əlavə edin.
```py
import django; django.setup()
```
Artıq `Tools > Python Console` menyusundan rahat istifadə edə bilərsiz.
Baxmayaraq ki PyCharm-ın ödənişli lisenziyalı versiyasında bu hazır gəlir :smiley: Community Edition-da eyni şey üçün xırdaca düzəliş lazımdır.
Uğurlar !