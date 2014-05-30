## Bir neçə Python daxili funksiyası haqqında
Səhifə any(), all(), enumerate(), zip() daxili funksiyaları haqqındadır.

### Any()
any() daxili funksiyası arqumentdə verilmiş iterasiya olunan obyektin elementlərindən biri məntiqi doğru olduğu halda doğru qaytarır. Daha çox iterasiya olunan obyektin elementlərinin ən azından birinin verilmiş şərtə uyğunluğunu yoxlamaq üçün istifadə olunur. Məsələn:
```py
a = (2, 4, 8, 45, 78)
def check(itera, cond)
    for num in itera:
        if num > cond:
            return True

if check(a, 10):
    print("Elementlərdən ən azı biri şərti ödəyir")
```
əvəzinə
```py
a = (2, 4, 8, 45, 78)
def check_any(itera, cond):
    return any((num for num in itera if num > cond))

if check(a, 10):
    print("Elementlərdən ən azı biri şərti ödəyir")
```
yazmaq olar.

### All()
all() daxili funksiyası (***any() funksiyasının əksinə***) arqumentdə verilmiş iterasiya olunan obyektin elementlərindən hamısı məntiqi doğru olduğu halda doğru qaytarır.
```py
a = (2, 4, 8, 45, 78)
def check(itera, cond)
    for num in itera:
        if not num > cond:
            return False
        else:
            return True

if check(a, 1):
    print("Elementlərdən hamısı şərti ödəyir")
```
əvəzinə
```py
a = (2, 4, 8, 45, 78)
def check_all(itera, cond):
    return all((num for num in itera if num > cond))

if check(a, 1):
    print("Elementlərdən hamısı şərti ödəyir")
```
yazmaq olar.

> *QEYD*: Sonradan yaradılmış siniflərin məntiqi doğruluq şərtləri öncədən bilinərsə obyektlərin birbaşa yoxlanmasını rahatlaşdırmaq üçün məntiqi doğruluq alqoritmini sinif yaradılarkən təyin etmək lazımdır. Bunun üçün təməl ***object*** sinfindən irsən alınmış [__bool__](https://docs.python.org/3.4/reference/datamodel.html#object.__bool__) metodunu yaradılan sinif daxilində yenidən təyin edib alqoritmi onun daxilində yazmaq lazımdır. Belə olduqda bu obyekt kolleksiyasının any(), all() və s. hallarda istifadəsi asanlaşır.

### Enumerate()
enumerate() daxili funksiyası arqumentdə verilmiş kolleksiyasını, onun hər elementi ilə verilmiş ədəddən başlayaraq sıralanan yığımlar kolleksiyasıobyektinə çevirir çevirir.
```py
adlar = ("Əli", "Vəli", "Pirvəli")
en_adlar = enumerate(adlar)
print(list(en_adlar)) # -> [(0, 'Əli'), (1, 'Vəli'), (2, 'Pirvəli')]

en_adlar = enumerate(adlar, start=60)
print(list(en_adlar)) # -> [(60, 'Əli'), (61, 'Vəli'), (62, 'Pirvəli')]
```
Daha çox iterasiya zamanı kolleksiya elementlərin indekslərinin emalını asanlaşdlrmaq üçün istifadə edilir.
```py
adlar = ("Əli", "Vəli", "Pirvəli")
for i, e in enumerate(adlar):
    print("Index {} -> {}".format(i,e))
```