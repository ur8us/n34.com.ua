---
title: RigExpert S/D
description: Перший USB-керований трансиверний інтерфейс RigExpert, представлений у 2003 році.
sidebar_position: 3
authors:
  - editorial-team
status: Draft
tags:
  - products
  - transceiver-interfaces
  - rigexpert-sd
---

<div className="rf-practice">

<div className="rf-kicker">RF Product Archive · Початок USB-напряму</div>

# RigExpert S/D

<p className="rf-deck">Ранній USB-керований трансиверний інтерфейс RigExpert, представлений радіоаматорській спільноті у 2003 році. Пристрій спочатку мав назву RigExpert, а згодом був перейменований на RigExpert S/D.</p>

<p className="rf-meta"><strong>Статус:</strong> Чернетка · <strong>Остання перевірка:</strong> 14 грудня 2026 року (частково) · <strong>Відповідальний редактор:</strong> Не призначено</p>

<div className="rf-short-answer">
<strong>Коротко.</strong> RigExpert S/D поєднував комп’ютер і аматорський трансивер для керування радіостанцією, перемикання передавання та роботи цифровими видами зв’язку.
</div>

## Призначення

<div className="rf-grid-2">
<div>

RigExpert S/D створювався як інтерфейс між комп’ютером і аматорським трансивером. За [оригінальним керівництвом](https://www.rigexpert.com/files/product_documentation/sd/re_manual.pdf#page=4), інтерфейс мав вбудовані 16-бітні АЦП і ЦАП, підтримував CAT, PTT і FSK та містив електронний CW-ключ для одно- або двопелюсткового маніпулятора.

</div>
<div className="rf-calc-card">

### Елементи передньої панелі

- **ON**: індикатор живлення
- **CW** і **PTT**: індикатори телеграфного ключа й увімкнення передачі
- Роз’єм 3,5 мм для телеграфного маніпулятора

</div>
</div>

## Програмована логіка CPLD

У документованій ревізії 2.3 інтерфейсу MixW RigExpert використано CPLD Altera MAX 3000A. На [заводській принциповій схемі](https://rigexpert.com/files/tech/USBSC23.pdf#page=1) мікросхему **EPM3064ALC44** позначено як **U3**.

<div className="rf-note">
<strong>Межі перевірки.</strong> Схема підтверджує використання CPLD у ревізії 2.3. Вона не встановлює, чи була ця мікросхема в першій версії 2003 року, і не розкриває вмісту запрограмованої логіки.
</div>

## Історичне значення

Старий офіційний сайт RigExpert називає цей пристрій першим USB-керованим трансиверним інтерфейсом компанії. Наступною моделлю у 2004 році став RigExpert Tiny, який у корпоративній хронології описано як простіший і функціональніший розвиток RigExpert S/D.

У [грудневому огляді FUNKAMATEUR за 2004 рік](https://www.worldradiohistory.com/INTERNATIONAL/FunkAmateur/FunkAmateur-2004-12.pdf#page=26) Рудольф Пілер (DL3AYJ) називає Ніка Федосєєва (UT2UZ) і Дениса Нечитайлова розробниками USB-рішення. На [рис. 6, с. 1220](https://www.worldradiohistory.com/INTERNATIONAL/FunkAmateur/FunkAmateur-2004-12.pdf#page=28) показано дистанційну роботу через мережу: на одному ПК працює MixW, а на іншому, під’єднаному до трансивера через RigExpert, працює TEOAN. Така конфігурація передавала звук і команди керування радіостанцією між двома ПК.

## Зображення

В огляді FUNKAMATEUR є фотографії передньої й задньої панелей та плати. Ревізію плати на цих фотографіях не підтверджено.

Тимчасове джерело фотографій пристрою — архівне оголошення eBay продавця **Alan’s This and That**, Olney, Maryland, USA:

- [RigExpert SD Ham Radio Sound Card Computer Interface](https://www.ebay.com/itm/185830579794)

Сам файл фотографії поки не додано до репозиторію. Його слід замінити власним або корпоративним архівним фото з підтвердженим походженням.

## Джерела та перевірка

- [About us — старий офіційний сайт RigExpert](https://old.rigexpert.com/about/about-us/)
- [Про компанію — старий офіційний сайт RigExpert](https://old.rigexpert.com/uk/about/about-rig-expert/)
- [Архівне оголошення eBay з фотографіями пристрою](https://www.ebay.com/itm/185830579794)

- [Принципова схема MixW RigExpert, ревізія 2.3](https://rigexpert.com/files/tech/USBSC23.pdf#page=1)
- [Оригінальне керівництво MixW RigExpert, с. 4–5](https://www.rigexpert.com/files/product_documentation/sd/re_manual.pdf#page=4)
- [Рудольф Пілер (DL3AYJ), «Amateurfunk aus dem Zauberkasten: RigExpert vorgestellt», FUNKAMATEUR, 12/2004, с. 1218–1220](https://www.worldradiohistory.com/INTERNATIONAL/FunkAmateur/FunkAmateur-2004-12.pdf#page=26)

Сторінка залишається чернеткою. Неверифікованими залишаються комплектність, точні дати виробництва й відмінності між апаратними ревізіями.

</div>
