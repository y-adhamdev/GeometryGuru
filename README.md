**GeometryGuru dasturini yarating**

Konsol dasturi ishga tushishi bilan shakllarni tanlash menyusi ko‘rinsin. Foydalanuvchi shaklni raqam bilan tanlasin. Har bir shakl tanlangandan keyin yuzani yoki perimetrni hisoblash menyusi chiqsin. Tanlangan amalga mos o‘lchamlarni foydalanuvchidan so‘rang va hisoblangan natijani chiqaring. Hisoblashda quyidagi alohida metodlardan foydalaning.

Asosiy menyuda `1 - Doira`, `2 - To'g'ri to'rtburchak`, `3 - Kvadrat`, `0 - Chiqish` tanlovlari bo‘lsin. Shakl menyusida `1 - Yuza`, `2 - Perimetr`, `0 - Orqaga` ko‘rsatilsin. `0 - Orqaga` tanlovi asosiy menyuga qaytarsin; asosiy menyudagi `0 - Chiqish` dasturdan `Xayr!` xabari bilan chiqarsin. Noto‘g‘ri tanlovda `Noto'g'ri tanlov.` chiqib, tegishli menyu qayta ko‘rsatilsin. O‘lchamlar musbat sonlar bo‘lsin.

Menyularni chiqaradigan `void` qaytaruvchi `ShowMainMenu()` va `ShowCalculationMenu()` metodlarini yozing. Har bir shaklning yuzasi va perimetrini hisoblaydigan `double` qaytaruvchi alohida metodlardan foydalaning:

| Shakl | Metod | Hisoblash |
| --- | --- | --- |
| Doira | `GetCircleArea(double radius)` | `Math.PI * radius * radius` |
| Doira | `GetCirclePerimeter(double radius)` | `2 * Math.PI * radius` |
| To‘g‘ri to‘rtburchak | `GetRectangleArea(double width, double height)` | `width * height` |
| To‘g‘ri to‘rtburchak | `GetRectanglePerimeter(double width, double height)` | `2 * (width + height)` |
| Kvadrat | `GetSquareArea(double side)` | `side * side` |
| Kvadrat | `GetSquarePerimeter(double side)` | `4 * side` |

Yuza va perimetrni kasrdan keyin ikki xona bilan chiqaring. Faqat tanlangan shakl va amal uchun kerakli o‘lchamlarni so‘rang: doira uchun radius, to‘g‘ri to‘rtburchak uchun eni va bo‘yi, kvadrat uchun tomon uzunligi.

| Ketma-ket kiritishlar | Amal | Kutilgan natija |
| --- | --- | --- |
| `1`, `1`, `2`, `0`, `0` | Doira yuzasi; ortga qaytish; chiqish | `Radius: 2`; `Yuza: 12.57`; `Xayr!` |
| `1`, `2`, `2`, `0`, `0` | Doira perimetri; ortga qaytish; chiqish | `Radius: 2`; `Perimetr: 12.57`; `Xayr!` |
| `2`, `1`, `3`, `4`, `0`, `0` | To‘g‘ri to‘rtburchak yuzasi; ortga qaytish; chiqish | `Eni: 3`; `Bo'yi: 4`; `Yuza: 12.00`; `Xayr!` |
| `2`, `2`, `3`, `4`, `0`, `0` | To‘g‘ri to‘rtburchak perimetri; ortga qaytish; chiqish | `Eni: 3`; `Bo'yi: 4`; `Perimetr: 14.00`; `Xayr!` |
| `3`, `1`, `4`, `0`, `0` | Kvadrat yuzasi; ortga qaytish; chiqish | `Tomon: 4`; `Yuza: 16.00`; `Xayr!` |
| `3`, `2`, `4`, `0`, `0` | Kvadrat perimetri; ortga qaytish; chiqish | `Tomon: 4`; `Perimetr: 16.00`; `Xayr!` |
