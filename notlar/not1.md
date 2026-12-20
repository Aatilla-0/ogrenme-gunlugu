# srand Komutu

## Nerede karşılaştım?
Bana verilen başka bir ödevi yaparken kullanmam istendi

## Ne öğrendim?
srand komutunun nasıl çalıştığı ve nasıl kullanıldığını öğrendim.

## Örnek
```cpp
#include <iostream>
#include <cstdlib>
#include <ctime>

using namespace std;

int main(){
 srand(time(0));
 int sayi = rand() %100 + 1;
 cout << sayi << endl;
 return 0;
}
```
yazılınca her çalıştırıldığında 1 ile 100 arası rastgele sayı vericektir

## Kaynakça
[cppreference.com](https://cppreference.com)
