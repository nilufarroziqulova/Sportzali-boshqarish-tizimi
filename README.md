# Sport zalini boshqarish tizimi (`sportzal-boshqaruv`)

**Loyihalarni boshqarish** fani bo‘yicha 1–5-laboratoriya ishlari doirasida **Ro‘ziqulova Nilufar (233-guruh)** tomonidan ishlab chiqilgan MVP loyiha.

## Imkoniyatlar
- **Mijozlar va abonementlar:** mijozlarni ro‘yxatga olish, oylik abonement muddati (`is_membership_active`) va to‘lovini (`calculate_membership_fee`) hisoblash.
- **Trenerlar va mashg‘ulotlar:** trenerlarni biriktirish, guruh/individual mashg‘ulotlarga yozilish (`can_book_session`).
- **To‘lovlarni boshqarish:** abonement va shaxsiy trener to‘lovlarini qayd etish va umumiy tushumni kuzatish.
- **GitHub Pages / Offline rejim:** `index.html` FastAPI serverisiz ham brauzerda (`localStorage` orqali) to‘liq ishlaydi.

## Ishga tushirish va testlash
```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
pytest -v
```
