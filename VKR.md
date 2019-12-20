__Тема ВКР:__ Разработка системы сбора персональных данных в дисконтной программе лояльности

__Тема курсового проекта:__ Сбор анкет и мониторинг легальности обработки ПДн

__Объект исследования:__ Дисконтная программа лояльности

__Предмет исследования:__ Система сбора персональных данных в дисконтной программе лояльности

__Процессы верхнего уровня:__

А1 Управлять (относится к внешней среде; обеспечивает соответствие требованиям к форме анкетирования и персоналу для проведения анкетирования; поддерживается внешней системой электронного документооборота)

А2 Подготавливать (относится к внешней среде; обеспечивает наличие формы анкетирования и квалифицированного персонала; поддерживается внешними системами электронного документооборота и дистанционного обучения персонала соответственно)

А3 Обрабатывать (относится к внутренней среде; поддерживается системой сбора и хранения ПДн)

А4 Контролировать (относится к внешней среде; обеспечивает оперативное обновление согласий на обработку ПДн согласно законодательству (ФЗ-152); поддерживается внешней базой данных и ответственными за процесс менеджерами)

__Цель моделирования:__ Определение автоматизируемых функций

__Точка зрения:__ Менеджер по продажам

## Контекстная диаграмма А0 "Обработка ПДн":
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/%D0%900.png)

## Декомпозиция блока А0 "Обработка ПДн":
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/%D0%94%D0%B5%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%B7%D0%B8%D1%86%D0%B8%D1%8F%D0%900.png)

## Декомпозиция блока А1 "Определение требований к форме анкетирования и персоналу:
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/%D0%94%D0%B5%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%B7%D0%B8%D1%86%D0%B8%D1%8F%D0%901.png)

## Декомпозиция блока А3 "Загрузка ПДн":
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/%D0%94%D0%B5%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%B7%D0%B8%D1%86%D0%B8%D1%8F%D0%903.png)

## Определение основных средств автоматизации:

-Определение конфигурации технических средств - SQL сервер, пк.

-Определение конфигурации программных средств - одноуровневая (приложение).

-Определение допустимых видов хранилищ и их размещения - база данных на SQL сервере, память устройства.

## Декомпозиция блока А33 "Обработка полученных данных" в DFD:
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/%D0%94%D0%B5%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%B7%D0%B8%D1%86%D0%B8%D1%8F%D0%9033(DFD).png)

## Декомпозиция блока А4 "Контроль правомерности действий" в DFD:
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/%D0%94%D0%B5%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%B7%D0%B8%D1%86%D0%B8%D1%8F%D0%904(DFD).png)
[Проект RAMUS](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Lab4.rsf)

# ER-Диаграмма (диаграммы классов без атрибутов) для всех потоков
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Potoki.png)

[код ее построения](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Potoki.txt)

# ER-Диаграмма (диаграммы классов без атрибутов) для всех ролей
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Roles.png)

[код ее построения](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Roles.txt)

# ER-Диаграмма (диаграммы классов без атрибутов) для всех модулей
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Modules.png)

[код ее построения](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Modules.txt)

