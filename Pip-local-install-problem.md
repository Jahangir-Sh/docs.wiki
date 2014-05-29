## Pip local install problem
Proekti virtual mühitdə yaradarkən python paketlərinin quraşdırılması zamanı bəzən python mühitinin avtomatik təyin edilməsi baş vermir. Nəticədə paket idarəçisi paketləri qlobal quraşdırmağa cəhd edir. Əgər bu paket qlobal olaraq mövcuddursa xəbərdarlıq edilir, deyilsə istifadəçi haqqlarından **asılı olaraq** quraşdırır. Paketlərin lazımi mühitə quraşdırılması üçün aşağıdakıları etmək lazımdır.
> Verilmiş həll Linux mühitində test olunub və sistemdə virtualenv alətinin artıq yükləndiyini nəzərdə tutur.

```sh
cd <proyekt_qovluğu>
virtualenv .venv
export PYTHONUSERBASE=/home/<istifadəçi_adı>/<proekt_qovuluğuna_yol>/.venv
#Məsələn export PYTHONUSERBASE=/home/veli/Projects/proyekt_test/.venv
source .venv/bin/activate
pip install --user django
```
> **DİQQƏT**: Hazırki istifadəçi mühitində mühit dəyişəninə (*PYTHONUSERBASE*) görə standart python 
interaktiv açılışı zamanı (*qlobal deyil*) proyektin mühiti nəzərə alınacaqdır. Açar məqamın verilmiş mühit dəyişəninin olduğunu bilərək həlli istədiyiniz kimi uyğunlaşdıra bilərsiniz.

Paketlərin düzgün işlək olmasını yoxlayıb istifadə edin.
Uğurlar !!!  :v:  
```py
$ python3
>>> import django
>>> print(django.get_version())
1.6.5
```
