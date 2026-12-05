---
layout: cp-chapter
act: 2
actTitle: CONCEPT
---

## Концепт

Как мы решаем задачу

<!--
Теперь про решение: от идеи к сценарию пользователя.
-->

---
layout: cp-slide
---

## Пользовательский путь

<div class="flow">
  <div class="card" v-click="1"><h3>01 · Вход</h3>Где пользователь встречает продукт</div>
  <div class="arrow" v-click="2">▶</div>
  <div class="card" v-click="2"><h3>02 · Действие</h3>Ключевой сценарий в один шаг</div>
  <div class="arrow" v-click="3">▶</div>
  <div class="card ok" v-click="3"><h3>03 · Результат</h3>Что он получает в итоге</div>
</div>

<div style="margin-top: 1.5rem" v-click="4">
  <span class="chip">мобайл</span>
  <span class="chip magenta">доступность</span>
  <span class="chip yellow">дизайн-система</span>
</div>

<!--
[click] Пользователь попадает в продукт через [точка входа].
[click] Дальше делает одно ключевое действие: [действие].
[click] И получает [результат].
[click] Принципы, которые держали в голове: мобайл, доступность и собственная дизайн-система.
-->

---
layout: cp-cols
leftWidth: 50%
---

## Было → стало

<v-clicks>

- Что раздражало в старом сценарии
- Сколько шагов было
- Где пользователь терялся

</v-clicks>

::right::

<div class="cards">
  <div class="card no"><h3>До</h3>Скриншот или схема старого флоу</div>
  <div class="card ok"><h3>После</h3>Скриншот или схема нашего флоу</div>
</div>

<!--
Сравним с тем, как было.
[click] Раньше [что раздражало].
[click] На это уходило [N] шагов.
[click] И пользователь терялся на [этапе].
Справа — как стало у нас.
-->
