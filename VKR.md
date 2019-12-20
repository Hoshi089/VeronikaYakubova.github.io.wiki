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
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/A00.png)

## Декомпозиция блока А0 "Обработка ПДн":
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/A0.png)

## Декомпозиция блока А1 "Определение требований к форме анкетирования и персоналу:
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/A1.png)

## Декомпозиция блока А3 "Загрузка ПДн":
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/A3.png)

## Определение основных средств автоматизации:

-Определение конфигурации технических средств - SQL сервер, пк.

-Определение конфигурации программных средств - двухуровневая.

-Определение допустимых видов хранилищ и их размещения - база данных на SQL сервере, память устройства.

## Декомпозиция блока А33 "Обработка полученных данных" в DFD:
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/A33.png)

## Декомпозиция блока А4 "Контроль правомерности действий" в DFD:
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/A4.png)
[Проект RAMUS](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Lab4.rsf)

# ER-Диаграмма (диаграммы классов без атрибутов) для всех потоков
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Potoki1.png)

[код ее построения](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Potoki.txt)

# ER-Диаграмма (диаграммы классов без атрибутов) для всех ролей
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Roles1.png)

[код ее построения](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Roles.txt)

# ER-Диаграмма (диаграммы классов без атрибутов) для всех модулей
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Modules1.png)

[код ее построения](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Modules1.txt)

# Расчетная часть

[Файл с расчетами](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Potoki.txt)

Расчет невыровненных функциональных точек:
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Modules1.png)

Определение числовых показателей для трудозатрат на разработку программных средств:

Методом FPA/IFPUG
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Modules1.png)

Расчеты, выполненные первым методом FPA IFPUG, позволяют оценить сложность требуемых для создания информационной системы программных средств в 67 выровненных функциональных точек, а объем программного кода на языках программирования высокого уровня – 3283 строк кода.

Методом COCOMO II
![Image alt](https://github.com/Hoshi089/VeronikaYakubova.github.io/blob/master/Modules1.png)

Расчеты, выполненные вторым методом COCOMO II, позволяют оценить общие трудозатраты проекта разработки программных средств в 13 человеко-месяцев, а ожидаемую продолжительность проекта – в 8 месяцев.


