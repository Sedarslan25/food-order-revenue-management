# Sipariş ve Gelir Takibi

**C11 ile menü kayıtlarını, sipariş kuyruğunu ve gelir hesabını yöneten dosya tabanlı konsol uygulaması.**

Menüye eklenen bir ürün siparişe dönüşür. Kuyruktaki sipariş işlendiğinde tutarı gelir hesabına yansır.

## Örnek kullanım

Bir ürün ekleyin ve iki sipariş oluşturun. İlk siparişi işledikten sonra bekleyen siparişlerle gelir dosyasını karşılaştırın. Bağlı listeler ve dosya işlemleri bu adımları birbirine bağlar.

## Çalıştırma

Proje kökünde `gcc -std=c11 src/main.c -o food-order-system` komutuyla derleyin. Programı aynı dizinde başlatın ki data klasörüne erişebilsin.

<details>
<summary>Teknik ayrıntılar ve kurulum notları</summary>

## Scope

- Add, list, and remove menu items.
- Create orders from existing menu items.
- Process queued orders and calculate revenue.
- Persist menu, orders, and revenue records in `data/`.

## Build

```bash
gcc -std=c11 -Wall -Wextra -pedantic src/main.c -o food-order-system
./food-order-system
```

Run from the repository root so the application can read the `data/` directory.

## Notes

This is an academic data-structures project. The uploaded version keeps the original linked-list and file-I/O design while adding safer string limits, missing-file handling, and invalid menu-item checks.

## Tech

C11, linked lists, file I/O

</details>
