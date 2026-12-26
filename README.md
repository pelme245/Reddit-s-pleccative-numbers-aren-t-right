# Reddit-s-pleccative-numbers-aren-t-right
Я опроверг Реддитовские плеккативные числа (120°) и написал свой вариант! (Я в 7 классе)
# Геометрическая интерпретация знаков и операций (Концепция поворотов)

Этот проект представляет собой математическое исследование и попытку переосмыслить стандартную арифметику знаков (`+`, `-`) и мнимой единицы (`i`) через геометрию поворотов, векторы и понятие количества.

## Основная идея

В классической алгебре правило «минус на минус дает плюс» часто принимается как аксиома. В данной концепции операции со знаками рассматриваются не просто как абстрактные правила, а как **повороты на координатной плоскости** и **комбинации направлений**.

### 1. Числа: Путь или Количество?
* **Числа** рассматриваются как **количество** (модуль или величина).
* **Знаки** определяют направление и угол поворота этого количества на плоскости.

### 2. Геометрия поворотов (Углы)
Стандартная числовая прямая расширяется до плоскости с помощью углов поворота:
* **`+` (Плюс):** $0^\circ$ или $360^\circ$ (полный оборот, исходное направление).
* **`-` (Минус):** $180^\circ$ (разворот в противоположную сторону).
* **`i` или `|` (Вертикальная ось / Мнимая единица):** $90^\circ$ (поворот на прямой угол).
* **`-i` или `-|`:** $270^\circ$ ($90^\circ + 180^\circ$).

### 3. Взаимодействие знаков (Сложение углов при умножении)
При умножении чисел их углы поворота складываются, а при делении — вычитаются:

* **Минус на минус дает плюс:** 
  $$180^\circ + 180^\circ = 360^\circ \equiv 0^\circ \implies (-1) \cdot (-1) = +1$$
* **Поворот на $90^\circ$ (Введение оси `|` / `i`):**
  Если стандартный минус — это поворот на $180^\circ$, то его можно разбить на два шага по $90^\circ$:
  $$90^\circ + 90^\circ = 180^\circ \implies i \cdot i = -1$$
  *(В заметках также исследуется гипотеза с углом $120^\circ$ для трехмерного/трехфазного разделения, которая показывает, что при трех шагах по $120^\circ$ система возвращается в $360^\circ$, что нарушает классическое правило парности знаков: $(-)\cdot(-)\cdot(-) \neq (+)$).*

### 4. «Двойной плюс» и четность
В рамках исследования вводится понятие структурного состава знака:
* Знак `-` можно представить как конструкцию из двух перпендикулярных элементов («двойной плюс» или две оси по $90^\circ$).
* **Правило четности:** Четное количество одинаковых поворотов на $180^\circ$ возвращает вектор в положительное направление (`+`), нечетное — оставляет в отрицательном (`-`).
* **Правило для `i` (`|`):**
  * $i \cdot i = -1$ ($90^\circ + 90^\circ = 180^\circ$)
  * $-i \cdot i = +1$ ($270^\circ + 90^\circ = 360^\circ$)
  * $i \cdot (-1) = -i$ ($90^\circ + 180^\circ = 270^\circ$)

### 5. Арифметика сложения и вычитания с новой осью
Поскольку числа на горизонтальной оси (`1`, `-1`) и вертикальной оси (`i`, `-i`) лежат в разных измерениях (ортогональны), они **не смешиваются** при простом сложении:
* $-1 + 2 = 1$ (одна ось)
* $-1 - 1i = -1 - 1i$ (не изменяется, образует комплексное число / вектор на плоскости)
* $3 + 2 - 1 + (-1i) = 4 - 1i$

---

## Статус проекта
Исследовательские заметки / Черновик математической модели. Формализация визуальной интуиции комплексных чисел и векторной алгебры.
# Geometric Interpretation of Signs and Operations (The Concept of Rotations)

This repository contains a mathematical exploration and visual conceptualization of standard sign arithmetic (`+`, `-`) and the imaginary unit (`i`) through the lens of geometric rotations, vectors, and the distinction between quantity and direction.

## Core Concept

In classical algebra, rules like "a negative times a negative equals a positive" are often taught as pure axioms. This model reinterprets algebraic signs not as abstract rules, but as **rotational transformations on a 2D plane**.

### 1. Numbers: Path vs. Quantity?
* **Numbers** represent **quantity** (magnitude).
* **Signs** define the direction and the angle of rotation applied to that quantity.

### 2. Geometry of Rotations (Angles)
The traditional 1D number line is expanded into a 2D coordinate plane using rotational angles:
* **`+` (Plus):** $0^\circ$ or $360^\circ$ (full rotation, original direction).
* **`-` (Minus):** $180^\circ$ (reversal to the opposite direction).
* **`i` or `|` (Vertical Axis / Imaginary Unit):** $90^\circ$ (quarter-turn rotation).
* **`-i` or `-|`:** $270^\circ$ ($90^\circ + 180^\circ$).

### 3. Sign Interaction (Angle Addition in Multiplication)
When multiplying terms, their rotational angles add up; when dividing, the angles subtract:

* **Minus times minus equals plus:**
  $$180^\circ + 180^\circ = 360^\circ \equiv 0^\circ \implies (-1) \cdot (-1) = +1$$
* **The $90^\circ$ Turn (Deriving `|` / `i`):**
  Since a minus sign represents a $180^\circ$ turn, it can be split into two consecutive $90^\circ$ turns:
  $$90^\circ + 90^\circ = 180^\circ \implies i \cdot i = -1$$
  *(Note: The handwritten notes also test a $120^\circ$ rotational hypothesis. Three $120^\circ$ turns equal $360^\circ$, which demonstrates why $120^\circ$ breaks standard binary sign parity: $(-)\cdot(-)\cdot(-) \neq (+)$).*

### 4. "Double Plus" and Parity Rules
The notes explore the structural composition of signs:
* A `-` sign can be conceptualized as two orthogonal $90^\circ$ components.
* **Parity Rule:** An even number of $180^\circ$ rotations returns the vector to the positive state (`+`), while an odd number leaves it negative (`-`).
* **Operations with `i` (`|`):**
  * $i \cdot i = -1$ ($90^\circ + 90^\circ = 180^\circ$)
  * $-i \cdot i = +1$ ($270^\circ + 90^\circ = 360^\circ$)
  * $i \cdot (-1) = -i$ ($90^\circ + 180^\circ = 270^\circ$)

### 5. Addition and Subtraction Across Axes
Because numbers on the horizontal axis (`1`, `-1`) and the vertical axis (`i`, `-i`) are orthogonal, they do not merge during addition:
* $-1 + 2 = 1$ (same axis)
* $-1 - 1i = -1 - 1i$ (remains unmerged, forming a 2D vector / complex number)
* $3 + 2 - 1 + (-1i) = 4 - 1i$

---

## Project Status
Research notes / Conceptual draft. An intuitive rediscovery and formalization of complex numbers and 2D vector rotations.
## Original Handwritten Notes / Оригинальные заметки

| Page 1 / Страница 1 | Page 2 / Страница 2 |
| :---: | :---: |
| ![Notes Part 1](Фотографии/IMG-20261226-WA0020.jpeg) | ![Notes Part 2](Фотографии/IMG-20261226-WA0017.jpeg) |
