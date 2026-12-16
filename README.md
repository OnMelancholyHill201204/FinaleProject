# :party_sunny: Arduino Weather Station
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DHT11](https://img.shields.io/badge/Sensor-DHT11-blue?style=for-the-badge)
![LCD](https://img.shields.io/badge/Display-LCD%2016x2-purple?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0.0-green?style=for-the-badge)

Проєкт метеостанції на базі Arduino який вимірює температуру та вологість і відображає на LCD- дісплеї

---

## :sparkles: Можливості
:white_check_mark: Вимірювання температури.
:white_check_mark: Вимірювання вологості.
:white_check_mark: Відображення даних на LCD 16x2
:white_check_mark: Просте та розумне підключення

## :electric_plug: Схема підключення
![LCD](https://eu-prod.asyncgw.teams.microsoft.com/v1/1f80424c-d084-4b8b-bdf9-84daada37c0e/objects/0-csea-d2-98561093562509e39539f1007fb34500/views/imgpsh_fullsize)

## :rocket: Запуск проєкту
:one: Встановити бібліотеки DTH та Якусь ще
:two: Завантажте код у Arduino IDE
:three: Зберіть схему за зообреженням
:four: Відкрийте монітор порту або перегляньте на LCD

## :gear: Використані компоненти
| Компоненти | Кількість | Опис |
| --- | --- | --- |
| :infinity: Arduino Uno | 1 | Мікроконтроле |
| DHT11 | 1 | Датчик температері і вологості |
| LCD 16x2 (I2C) | 1 | Дисплей для виведення даних |
| З'єднувалтні дроти | 1 | Для підключення компонентів |

## :computer: Приклад коду
```c
#include <DHT.h>
#include <LiquidCrystal_I2C.h>

#define DHTPIN 2
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);
LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
    dht.begin();
    lcd.init();
    lcd.backlight();
}

void loop() {
    float temperature = dht.readTemperature();
    float humidity = dht.readHumidity();

    lcd.clear();

    if (isnan(temperature) || isnan(humidity)) {
        lcd.print("Sensor error!");
    } else {
        lcd.setCursor(0, 0);
        lcd.print("Temp: ");
        lcd.print(temperature);
        lcd.print(" C");

        lcd.setCursor(0, 1);
        lcd.print("Humidity: ");
        lcd.print(humidity);
        lcd.print("%");
    }

    delay(2000);
}
```

## :file_folder:  Структура рупозиторію
Чото там

| Автор | Ліцензія | Підтримайте проєкт |
| --- | --- | --- |
| Yehor | Просто поширюєтся за ліцензією МІТ | Поставте зірочку, якщо проєкт був корисним! |
