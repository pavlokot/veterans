# CLAUDE.md — veterans repo

## Що це

Інтерактивний квіз «Підбір державної житлової програми» для військових, ветеранів та ВПО.
Проєкт у рамках ініціативи захисту житлових прав військовослужбовців (HROMP / УАД).

## Стек

- Vanilla HTML + CSS + JavaScript (без фреймворків)
- Хостинг: GitHub Pages (auto-deploy через GitHub Actions)
- Збір відповідей: Google Apps Script (POST endpoint)

## Структура файлів

```
/
├── index.html                        # Весь сайт — один файл
├── CLAUDE.md                         # Цей файл
├── README.md                         # GitHub readme
└── .github/
    └── workflows/
        └── deploy.yml                # Auto-deploy на кожен пуш у main
```

## Деплой

Кожен пуш у гілку `main` → GitHub Actions → автоматичний деплой на GitHub Pages.
URL сайту: `https://pavlokot.github.io/veterans/`

Щоб увімкнути Pages вперше — зайди в репо → Settings → Pages → Source: **GitHub Actions**.

## index.html — ключові деталі

- Вся логіка, стилі та розмітка в одному файлі
- CSS-клас префікс: `uad-mortgage__`
- Data-атрибути для JS: `data-uad-mortgage`, `data-uad-screen`, `data-uad-back`, тощо
- Submit URL (Google Apps Script): задається через `data-uad-submit-url` на секції

## Логіка квізу

Дерево питань (`questions` об'єкт у JS):
1. `status` — категорія (мульти-вибір): військовослужбовець / УБД / ветеран / особа з інвалідністю
2. `disabilityGroup` — група інвалідності (якщо обрано інвалідність)
3. `idp` — статус ВПО
4. `occupied` — переміщення з окупованих територій
5. `housingRegister` — квартирний облік
6. `ownHousing` → `ownHousingArea` → `ownAlienated` → `ownAlienatedWhen` → `ownAlienatedArea`
7. `familyHousing` → `familyHousingArea` → `familyAlienated` → `familyAlienatedWhen` → `familyAlienatedArea`
8. `previousSupport` → `previousSupportType`
9. `result` — фінальна рекомендація

## Програми (`programs` об'єкт у JS)

| ID | Назва |
|----|-------|
| `eoselia3` | єОселя (3%) |
| `veteranHousing` | Держмолодьжитло для ветеранів |
| `youthHousing3` | Держмолодьжитло (3%) |
| `compensation` | Компенсація за жилі приміщення |
| `voucher` | Житловий ваучер |
| `certificates` | Житлові сертифікати / єВідновлення |
| `regional` | Регіональні програми |
| `consultation` | Потрібна перевірка |
| `registerAdvice` | Рекомендація стати на квартирний облік |

## Submit payload

Відправляється через `navigator.sendBeacon` або `fetch` (mode: no-cors) при показі результату.
Поля: submission_id, відповіді по всіх питаннях, program_ids, utm-параметри, raw_meta_json.

## Важливо при редагуванні

- Не міняти CSS-префікс `uad-mortgage__` без рефакторингу всього JS
- Після змін у `questions` або `programs` — перевірити всі гілки дерева вручну
- Токен для пушу зберігається тільки в сесії Claude — не комітити в репо
