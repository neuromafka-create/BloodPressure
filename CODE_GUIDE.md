# Разбор кода «Дневник здоровья»

Пошаговое объяснение каждого участка приложения для начинающего веб-разработчика.

---

## 1. Структура HTML-файла

Весь код живёт в одном файле `index.html`. Сверху вниз:

```
<!DOCTYPE html>          ← Объявление типа документа (HTML5)
<html lang="ru">         ← Корневой тег, язык — русский
<head>                   ← Мета-информация (не видна пользователю)
  <meta>                 ← Кодировка, масштаб, запрет кеширования
  <title>                ← Заголовок вкладки в браузере
  <style>                ← Все стили приложения (CSS)
</head>
<body>                   ← Видимая часть страницы
  <div class="container"> ← Центрированная обёртка (макс. 680px)
    ...секции приложения...
  </div>
  <script>               ← Весь JavaScript (логика приложения)
</script>
</body>
</html>
```

### Мета-теги кеширования (строки 6–8)

```html
<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate">
<meta http-equiv="Pragma" content="no-cache">
<meta http-equiv="Expires" content="0">
```

Говорят браузеру: **никогда не кешируй этот файл**. Каждый раз при открытии загружай свежую версию. Это важно при разработке — иначе браузер будет показывать старый код.

---

## 2. CSS — стили (строки 10–384)

### 2.1 CSS-переменные (`:root`)

```css
:root {
  --bg: #f0f4f8;
  --card: #ffffff;
  --text: #1a202c;
  --muted: #718096;
  --accent: #2b6cb0;
  --danger: #c53030;
  ...
}
```

`:root` — это самый верхний элемент HTML (то же, что `html`). Здесь объявляются **кастомные CSS-переменные** (начинаются с `--`). Они работают как «константы»: объявляете один раз, используете везде через `var(--имя)`.

**Зачем:** менять цвета и размеры в одном месте, а не искать по всему коду.

### 2.2 Базовый сброс стилей

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
```

`*` — ко всем элементам. Убирает стандартные отступы и меняет модель box-sizing:
- **content-box** (по умолчанию): `width` = только контент, padding и border прибавляются сверху
- **border-box**: `width` = контент + padding + border. Удобнее — пишете `width: 100%` и элемент точно влезает в родителя

### 2.3 Карточки (`.card`)

```css
.card {
  background: var(--card);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 20px 18px;
  margin-bottom: 16px;
}
```

Каждая секция приложения обёрнута в `<div class="card">`. Это создаёт единый визуальный стиль: белый фон, скруглённые углы, лёгкая тень, отступы.

### 2.4 Flexbox-раскладка (`.row`)

```css
.row {
  display: flex;
  gap: 12px;
}
.row > div { flex: 1; }
```

**Flexbox** — способ размещения элементов в строку или столбец.
- `display: flex` — включает flexbox
- `gap: 12px` — расстояние между дочерними элементами
- `flex: 1` — каждый дочерний `div` занимает **одинаковую ширину**

Итого: поля «Верхнее», «Нижнее», «Пульс» делят строку поровну.

### 2.5 Кнопки-переключатели (`.toggle-group`)

```css
.toggle-group button {
  flex: 1;
  border: 2px solid var(--border);
  background: #fff;
  color: var(--muted);
}
.toggle-group button.active {
  background: var(--accent);
  color: #fff;
  border-color: var(--accent);
}
```

Группа кнопок (Сутки/Неделя/Месяц) — тоже flexbox. Кнопки одинаковой ширины. Активная кнопка выделяется синим фоном. Класс `.active` переключается из JavaScript.

### 2.6 Всплывающая подсказка (`.chart-tooltip`)

```css
.chart-tooltip {
  position: absolute;       /* позиционируется относительно родителя */
  pointer-events: none;     /* не перехватывает клики мыши */
  transform: translate(-50%, -100%); /* центрируется над курсором */
}
```

Ключевые моменты:
- `position: absolute` — элемент «вырван» из потока и позиционируется по координатам `left`/`top`
- `pointer-events: none` — подсказка прозрачна для мыши, не мешает кликам по графику
- `transform: translate(-50%, -100%)` — сдвигает элемент так, чтобы его центр был точно над точкой (а не от левого верхнего угла)

### 2.7 Треугольник подсказки

```css
.chart-tooltip::after {
  content: "";
  border-left: 6px solid transparent;
  border-right: 6px solid transparent;
  border-top: 6px solid rgba(30, 41, 59, .95);
}
```

Псевдоэлемент `::after` рисует маленький треугольник «стрелку» внизу подсказки. Это чистый CSS-трюк: три прозрачных border'а + один цветной = треугольник.

### 2.8 Бейджи времени суток

```css
.seg-morning { background: #fef3c7; color: #92400e; }
.seg-afternoon { background: #fff7ed; color: #c2410c; }
.seg-evening { background: #f3e8ff; color: #7e22ce; }
.seg-night { background: #1e293b; color: #e2e8f0; }
```

Каждый бейдж — цветной «пилюля» с эмодзи. Цвета подобраны по ассоциации: жёлтый = утро, оранжевый = день, фиолетовый = вечер, тёмный = ночь.

### 2.9 Поворот текста для месяца

```css
/* Применяется через inline SVG-атрибут transform */
transform="rotate(-90, x, y)"
```

Для месячного графика надписи на оси X повёрнуты на -90° (снизу вверх), чтобы не налезали друг на друга. Поворот задаётся в SVG-атрибуте, а не в CSS.

---

## 3. HTML — разметка (строки 386–527)

### 3.1 Форма ввода (строки 392–429)

```html
<input type="datetime-local" id="dt">
<input type="number" id="sys" inputmode="numeric" placeholder="120">
<input type="number" id="pulse" inputmode="numeric" placeholder="70">
<input type="number" id="weight" inputmode="decimal" step="0.1">
<textarea id="note" maxlength="200"></textarea>
```

- `type="datetime-local"` — нативный picker даты/времени в браузере
- `type="number"` — только цифры, на телефонах показывает числовую клавиатуру
- `inputmode="numeric"` — подсказка для мобильных: показать цифровую клавиатуру
- `step="0.1"` — шаг ввода (для веса и сахара — с десятичными)
- `maxlength="200"` — ограничение длины заметки

### 3.2 Скрытый input для импорта

```html
<input type="file" id="importFile" accept=".csv,text/csv" style="display:none">
```

Скрытый элемент. JavaScript программно вызывает клик по нему (`document.getElementById("importFile").click()`), чтобы открыть диалог выбора файла. Стиль `display:none` прячет его, но он остаётся в DOM и работает.

### 3.3 SVG-элемент графика

```html
<svg id="chart" style="width:100%;height:220px;"></svg>
```

SVG (Scalable Vector Graphics) — формат для рисования векторной графики. Весь график рисуется JavaScript'ом, вставляя SVG-элементы в `<svg>` через `innerHTML`.

---

## 4. JavaScript — логика (строки 529–1492)

Весь код обёрнут в **немедленно вызываемую функцию** (IIFE):

```javascript
(function() {
  "use strict";
  // ...весь код...
})();
```

### 4.1 Зачем IIFE?

- Создаёт **изолированную область видимости** — переменные внутри не видны снаружи
- `"use strict"` — включает строгий режим: JavaScript будет ругаться на типичные ошибки (необъявленные переменные, дублирование параметров и т.д.)
- Скобки `()` в конце запускают функцию немедленно

### 4.2 Константы и состояние (строки 533–537)

```javascript
var STORAGE_KEY = "bp_entries";   // ключ для localStorage — записи
var SETTINGS_KEY = "bp_settings"; // ключ для localStorage — настройки
var chartRange = "day";           // текущий интервал графика
var chartMetrics = ["bp"];        // какие метрики отображены
var chartSegment = "all";         // фильтр по времени суток
```

Это **состояние приложения** — переменные, которые меняются при действиях пользователя. Все рендер-функции читают эти переменные, чтобы знать, что отображать.

### 4.3 Время суток (строки 539–552)

```javascript
var SEG_INFO = {
  morning:   { label: "Утро",  cls: "seg-morning",   color: "#d97706", emoji: "🌅" },
  afternoon: { label: "День",  cls: "seg-afternoon", color: "#ea580c", emoji: "☀" },
  evening:   { label: "Вечер", cls: "seg-evening",   color: "#7e22ce", emoji: "🌙" },
  night:     { label: "Ночь",  cls: "seg-night",     color: "#334155", emoji: "🌑" }
};

function getSegment(ts) {
  var h = new Date(ts).getHours();
  if (h >= 5 && h < 12) return "morning";
  if (h >= 12 && h < 18) return "afternoon";
  if (h >= 18 && h < 24) return "evening";
  return "night";
}
```

`SEG_INFO` — объект-словарь: для каждого ключа (`morning`, `afternoon`...) хранятся метаданные. Используется повсюду: в бейджах записей, цветах точек графика, подсказках.

`getSegment(timestamp)` — определяет время суток по часу. Диапазоны:
- 05:00–11:59 → утро
- 12:00–17:59 → день
- 18:00–23:59 → вечер
- 00:00–04:59 → ночь

### 4.4 Утилиты (строки 554–616)

```javascript
function pad(n) { return n < 10 ? "0" + n : "" + n; }
```

Добавляет ведущий нуль: `5` → `"05"`, `12` → `"12"`. Нужен для форматирования дат.

```javascript
function formatLocalDT(d) {
  return d.getFullYear() + "-" + pad(d.getMonth() + 1) + "-" + pad(d.getDate()) +
         "T" + pad(d.getHours()) + ":" + pad(d.getMinutes());
}
```

Форматирует дату для `<input type="datetime-local">`. Формат: `2026-07-16T14:30` (ISO 8601).

```javascript
function formatDate(ts) {
  return pad(d.getDate()) + "." + pad(d.getMonth() + 1) + "." + d.getFullYear() +
         " " + pad(d.getHours()) + ":" + pad(d.getMinutes());
}
```

Формат для отображения: `16.07.2026 14:30`.

```javascript
function escapeHtml(s) {
  var d = document.createElement("div");
  d.textContent = s || "";
  return d.innerHTML;
}
```

**Защита от XSS-атак.** Если пользователь введёт `<script>alert('hack')</script>` в заметке, этот код будет отображён как текст, а не исполнен. Приём: создаём невидимый `div`, вставляем текст через `textContent` (браузер экранирует опасные символы), читаем обратно через `innerHTML`.

```javascript
function isHigh(entry, s) {
  var bpHigh = (entry.sys && entry.sys >= s.sys) || (entry.dia && entry.dia >= s.dia);
  var sugarHigh = entry.sugar && s.sugar && entry.sugar >= s.sugar;
  var sugarLow = entry.sugar && s.sugarMin && entry.sugar <= s.sugarMin;
  return bpHigh || sugarHigh || sugarLow;
}
```

Проверяет, выходит ли запись за пороговые значения. Если да — запись подсвечивается красным.

### 4.5 Хранение данных в localStorage (строки 583–603)

```javascript
function loadEntries() {
  try {
    var raw = localStorage.getItem(STORAGE_KEY);
    return raw ? JSON.parse(raw) : [];
  } catch(e) { return []; }
}

function saveEntries(arr) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(arr));
}
```

**localStorage** — встроенное хранилище браузера. Данные сохраняются даже после закрытия вкладки.

- `getItem()` — читает строку по ключу
- `setItem()` — записывает строку по ключу
- `JSON.stringify()` — превращает массив объектов в строку
- `JSON.parse()` — обратно: строку в массив объектов

Формат данных в localStorage:
```json
[
  {"id":"1721145600000_abc12","ts":1721145600000,"sys":120,"dia":80,"pulse":70,"weight":75.5,"sugar":5.5,"note":"после прогулки"},
  ...
]
```

### 4.6 ID записи (строка 706)

```javascript
id: Date.now() + "_" + Math.random().toString(36).slice(2, 7)
```

Генерирует уникальный ID:
- `Date.now()` — текущее время в миллисекундах (уникально в пределах миллисекунды)
- `_` — разделитель
- `Math.random().toString(36)` — случайное число в base-36 (цифры + буквы)
- `.slice(2, 7)` — берём5 символов после "0."

Пример: `"1721145600000_a3f7k"`

### 4.7 Сохранение записи (строки 672–724)

```javascript
document.getElementById("saveBtn").addEventListener("click", function() {
  var sysVal = parseInt(sysInput.value, 10) || null;
  // ...парсим остальные поля...

  if (!sysVal && !diaVal && !pulseVal && !weightVal && !sugarVal) {
    alert("Введите хотя бы одно измерение");
    return;
  }
```

**Валидация:**
- `parseInt(str, 10)` — парсит строку в целое число, base 10
- `|| null` — если парсинг не удался (пустая строка → NaN), подставляем `null`
- Проверка: хотя бы одно поле должно быть заполнено
- Проверка: давление — оба значения (верхнее + нижнее) или ни одного

**Режим редактирования:**
```javascript
if (editingId) {
  // Находим запись по ID и обновляем поля
  var idx = entries.findIndex(function(x) { return x.id === editingId; });
  entries[idx].sys = sysVal;
  // ...
} else {
  // Создаём новую запись
  var entry = { id: ..., ts: ..., sys: sysVal, ... };
  entries.push(entry);
}
```

`editingId` — глобальная переменная. Если она не `null`, мы в режиме редактирования: находим существующую запись и обновляем её. Если `null` — создаём новую.

### 4.8 Редактирование записи (строки 744–772)

```javascript
entriesDiv.addEventListener("click", function(e) {
  var editBtn = e.target.closest(".entry-edit");
  if (editBtn) {
    var id = editBtn.getAttribute("data-id");
    var entry = loadEntries().find(function(x) { return x.id === id; });
    // Заполняем форму данными записи
    editingId = id;
    sysInput.value = entry.sys || "";
    // ...
    document.getElementById("saveBtn").textContent = "Сохранить изменения";
    document.getElementById("cancelEditBtn").classList.remove("hidden");
    window.scrollTo({ top: 0, behavior: "smooth" });
  }
});
```

**Делегирование событий.** Вместо вешания обработчика на каждую кнопку «Изменить», обработчик вешается на родительский `entriesDiv`. При клике `e.target.closest(".entry-edit")` ищет ближайшую кнопку среди потомков.

`window.scrollTo({ top: 0, behavior: "smooth" })` — плавно прокручивает страницу вверх, чтобы пользователь видел форму.

### 4.9 CSV-экспорт (строки 782–820)

```javascript
var csv = rows.map(function(r) {
  return r.map(function(c) { return '"' + c + '"'; }).join(";");
}).join("\r\n");

csv = "\uFEFF" + csv;
```

**Алгоритм:**
1. Создаём массив строк — первая строка заголовки, остальные — данные
2. Каждую ячейку оборачиваем в кавычки `"..."` и соединяем `;` (точка с запятой)
3. Строки соединяем `\r\n` (перевод строки в Windows-формате)
4. `\uFEFF` — BOM (Byte Order Mark) в начале файла. Excel без него может неправильно прочитать кодировку

**Скачивание файла:**
```javascript
var blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
var url = URL.createObjectURL(blob);
var a = document.createElement("a");
a.href = url;
a.download = "davlenie_20260716.csv";
a.click();
URL.revokeObjectURL(url);
```

- `Blob` — бинарный объект с данными
- `URL.createObjectURL()` — создаёт временную ссылку на файл в памяти браузера
- Программно создаём `<a>`, ставим `download` и `href`, вызываем `.click()` — браузер скачивает файл
- `revokeObjectURL()` — освобождаем память

### 4.10 CSV-импорт (строки 822–894)

```javascript
reader.readAsText(file, "UTF-8");
```

`FileReader` читает файл как текст. Кодировка UTF-8.

```javascript
var existingTs = {};
existing.forEach(function(en) { existingTs[en.ts] = true; });
// ...
if (existingTs[ts]) continue; // пропускаем дубликат
```

**Защита от дублей.** Создаём «множество» из временных меток существующих записей. Если запись с таким временем уже есть — пропускаем.

```javascript
function parseCsvLine(line) {
  var result = [];
  var cur = "";
  var inQ = false;
  for (var i = 0; i < line.length; i++) {
    var ch = line[i];
    if (inQ) {
      if (ch === '"') {
        if (line[i + 1] === '"') { cur += '"'; i++; }
        else inQ = false;
      } else cur += ch;
    } else {
      if (ch === '"') inQ = true;
      else if (ch === ";") { result.push(cur); cur = ""; }
      else cur += ch;
    }
  }
  result.push(cur);
  return result;
}
```

**Парсер CSV вручную.** Почему не `split(";")`? Потому что CSV может содержать кавычки внутри полей: `"заметка с ; точкой"`. Эта функция обрабатывает:
- Текст в кавычках — всё внутри `"..."` является одним полем
- Экранированные кавычки `""` — заменяются на одну кавычку `"`

### 4.11 Переключатели графика (строки 896–950)

```javascript
var rangeButtons = [
  { id: "dayBtn", val: "day" },
  { id: "weekBtn", val: "week" },
  { id: "monthBtn", val: "month" }
];
rangeButtons.forEach(function(r) {
  document.getElementById(r.id).addEventListener("click", function() {
    chartRange = r.val;
    rangeButtons.forEach(function(r2) {
      document.getElementById(r2.id).classList.toggle("active", r2.val === r.val);
    });
    renderChart();
    renderAvg();
  });
});
```

**Паттерн «массив конфигов + forEach».** Вместо трёх отдельных обработчиков — один цикл по массиву. При клике:
1. Меняем состояние `chartRange`
2. Проходим по ВСЕМ кнопкам и ставим класс `active` только нажатой (`.classList.toggle("active", условие)`)
3. Перерисовываем график и средние

Для метрик (Давление/Пульс/Вес/Сахар) — логика «множественного выбора»: можно включить несколько метрик одновременно. Кнопка «Давление» не может быть выключена (проверка `chartMetrics.length > 1`).

### 4.12 Рендер графика — `renderChart()` (строки 1009–1225)

Это самая большая и сложная функция. Разберём по шагам:

**Шаг 1: Подготовка данных (строки 1011–1078)**

```javascript
var days = chartRange === "day" ? 1 : chartRange === "week" ? 7 : 30;
var start = now - days * 24 * 60 * 60 * 1000;
```

Вычисляем начальную точку отсчёта. Для «сутки» — 24 часа назад, «неделя» — 7 дней, «месяц» — 30 дней.

```javascript
var filtered = entries.filter(function(e) {
  if (e.ts < start) return false;
  if (chartSegment !== "all" && getSegment(e.ts) !== chartSegment) return false;
  return series.some(function(s) { return e[s.key] != null; });
});
```

Фильтрация: убираем записи вне периода, вне выбранного времени суток и записи без данных для выбранных метрик.

Для недели/месяца данные **агрегируются по дням**:
```javascript
var dayMap = {};
filtered.forEach(function(e) {
  var dayKey = d.getFullYear() + "-" + pad(d.getMonth() + 1) + "-" + pad(d.getDate());
  if (!dayMap[dayKey]) dayMap[dayKey] = { ts: ..., sums: {}, counts: {} };
  series.forEach(function(s) {
    dayMap[dayKey].sums[s.key] += e[s.key];
    dayMap[dayKey].counts[s.key]++;
  });
});
```

Каждый день — объект с суммами и счётчиками. В конце делим сумму на количество → среднее.

**Шаг 2: Вычисление осей (строки 1096–1110)**

```javascript
var maxV = Math.max.apply(null, allVals);
var yMax = isFloat ? (maxV + padV) : Math.ceil((maxV + 5) / 10) * 10;
```

- Для целых чисел (давление, пульс): округляем ось Y вверх до ближайшего десятка
- Для дробных (вес, сахар): просто добавляем запас

**Шаг 3: Функции координат (строки 1112–1122)**

```javascript
function xPos(ts) {
  return padL + ((ts - start) / (now - start)) * plotW;
}
yPos = function(v) {
  return padT + plotH - ((v - yMin) / yRange) * plotH;
};
```

Преобразуют «реальные» значения (время, давление) в **пиксельные координаты** SVG.

- `xPos`: время → горизонтальная позиция. Чем позже время → правее
- `yPos`: значение → вертикальная позиция. Чем больше значение → выше (поэтому вычитаем из `plotH`)

**Шаг 4: Отрисовка SVG (строки 1127–1207)**

Весь график строится как массив SVG-строк:

```javascript
var svg = [];
svg.push('<rect .../>');           // фон
// сетка
svg.push('<line .../>');           // горизонтальные линии
svg.push('<text .../>');           // подписи оси Y
// пороговые линии
svg.push('<line ... stroke-dasharray="6,4"/>');  // пунктир
// данные
svg.push('<polyline points="..."/>');  // линия графика
svg.push('<circle .../>');              // точки на графике
// подписи оси X
svg.push('<text .../>');
// легенда
svg.push('<line .../>');
svg.push('<text .../>');
```

Финал:
```javascript
chartSvg.innerHTML = svg.join("");
chartSvg.setAttribute("viewBox", "0 0 " + W + " " + H);
chartSvg.style.height = H + "px";
```

- `innerHTML = svg.join("")` — собираем все строки в одну и вставляем в SVG
- `viewBox` — определяет видимую область SVG. Все координаты рисуются внутри этой области
- CSS height динамически меняется: 220px для суток/недели, 260px для месяца

### 4.13 Тултип — подсказка при наведении (строки 1461–1483)

```javascript
chartWrap.addEventListener("mousemove", function(ev) {
  var rect = chartSvg.getBoundingClientRect();
  var x = ev.clientX - rect.left;
  var closest = null, minDist = Infinity;
  chartPoints.forEach(function(p) {
    var d = Math.abs(p.x - x);
    if (d < minDist) { minDist = d; closest = p; }
  });
  if (!closest || minDist > 40) { chartTooltip.classList.add("hidden"); return; }
  // ...отрисовка подсказки...
});
```

**Алгоритм:**
1. `getBoundingClientRect()` — получаем координаты SVG на странице
2. `ev.clientX - rect.left` — позиция курсора внутри SVG
3. Ищем **ближайшую точку** графика (перебором всех `chartPoints`)
4. Если расстояние > 40px — подсказку не показываем

```javascript
chartPoints = data.map(function(e) {
  return { ts: e.ts, x: xOf(e, data.indexOf(e)), segment: e.segment, values: [...] };
});
```

`chartPoints` создаётся при каждом рендере графика. Хранит предвычисленные X-координаты для быстрого поиска ближайшей точки.

### 4.14 Средние значения — `renderAvg()` (строки 1293–1427)

Блок адаптируется к интервалу:

**Сутки** (строки 1312–1336):
```javascript
var pairs = recent.filter(function(e) { return e.sys != null && e.dia != null; });
var avgSys = pairs.reduce(function(a, b) { return a + b.sys; }, 0) / pairs.length;
```

`reduce()` — «сворачивает» массив в одно значение. Начальное значение `0`, на каждом шаге прибавляем `b.sys`. Итого: сумма всех верхних давлений. Делим на количество → среднее.

**Неделя** (строки 1338–1373):
- Группирует записи по дням (`dayMap`)
- Для каждого дня считает средние через `calcDayAvg()`
- Генерирует компактные карточки
- Добавляет строку тренда: вторая половина vs первая

**Месяц** (строки 1375–1427):
- Группирует по неделям (номер недели от начала года)
- Делит недели пополам
- Показывает только тренд

```javascript
function calcDayAvg(entries) {
  var r = {};
  var bp = entries.filter(function(e) { return e.sys != null && e.dia != null; });
  if (bp.length) {
    r.sys = bp.reduce(function(a, b) { return a + b.sys; }, 0) / bp.length;
    r.dia = bp.reduce(function(a, b) { return a + b.dia; }, 0) / bp.length;
  }
  // ...аналогично для pulse, weight, sugar...
  return r;
}
```

Утилита: принимает массив записей, возвращает объект со средними.

### 4.15 Тренд (строки 1253–1291)

```javascript
function trendArrow(diff, inverted) {
  if (Math.abs(diff) < 2) return '<span class="avg-trend-arrow trend-flat">→</span>';
  var up = inverted ? diff < 0 : diff > 0;
  return '<span class="avg-trend-arrow ' + (up ? 'trend-up' : 'trend-down') + '">' + (up ? '↑' : '↓') + '</span>';
}
```

- Разница < 2 → стабильно (→)
- Для давления: рост = ухудшение (↑ красный), снижение = улучшение (↓ зелёный)
- Для пульса/веса/сахара: логика инвертирована (`inverted = true`)

### 4.16 Рендер записей — `renderEntries()` (строки 952–1007)

```javascript
var entries = loadEntries().slice().sort(function(a, b) { return b.ts - a.ts; });
```

`.slice()` — копия массива (не мутируем оригинал). Сортировка по убыванию: новые записи сверху.

```javascript
var totalPages = Math.ceil(entries.length / pageSize);
var startIdx = (currentPage - 1) * pageSize;
var pageEntries = entries.slice(startIdx, startIdx + pageSize);
```

**Пагинация:** `Math.ceil` округляет вверх (11 записей / 5 на страницу = 3 страницы). `slice` берёт нужный «кусок».

```javascript
var html = pageEntries.map(function(e) {
  // ...собираем HTML-строку для каждой записи...
  return parts.join("");
}).join("");
entriesDiv.innerHTML = html;
```

Динамическая генерация HTML: `map()` превращает каждую запись в строку HTML, `join("")` склеивает, `innerHTML` вставляет в DOM.

### 4.17 Обработка ресайза (строки 1486–1490)

```javascript
var resizeTimer;
window.addEventListener("resize", function() {
  clearTimeout(resizeTimer);
  resizeTimer = setTimeout(renderChart, 200);
});
```

**Debounce.** При ресайзе окна `renderChart` вызывается не на каждый пиксель изменения, а через 200мс после последнего. Иначе график будет перерисовываться десятки раз в секунду при перетаскивании края окна.

---

## 5. Общие паттерны

### 5.1 Паттерн «рендер-всего»

```javascript
function renderAll() {
  renderEntries();
  renderChart();
  renderAvg();
}
```

Любое изменение данных (добавление, удаление, редактирование, импорт, настройки) вызывает `renderAll()`. Это простой подход: перерисовываем всё. В данном приложении это работает быстро, потому что данных немного.

### 5.2 Шаблоны строк для HTML

```javascript
parts.push('<div class="entry' + (high ? " high" : "") + '">');
```

JavaScript собирает HTML как строки. Тернарный оператор `условие ? значение1 : значение2` добавляет класс `high` только если запись «опасная».

### 5.3 XSS-защита

Везде, где данные от пользователя попадают в HTML:
```javascript
escapeHtml(String(e.sys))
escapeHtml(e.note)
```

Без этой функции пользователь мог бы ввести `<img src=x onerror=alert(1)>` в заметке и получить выполнение JavaScript.

---

## 6. Поток данных

```
Пользователь вводит данные
         │
         ▼
  saveBtn click → валидация → loadEntries() → push/find → saveEntries()
                                                              │
         ┌────────────────────────────────────────────────────┘
         ▼
     renderAll()
         │
    ┌────┼────┐
    ▼    ▼    ▼
 renderEntries()  renderChart()  renderAvg()
    │    │              │              │
    ▼    ▼              ▼              ▼
  localStorage ←─── JSON.stringify ───→ JSON.parse ───→ отрисовка
```

---

## 7. Маппинг строк кода к функциям

| Строки | Функция | Что делает |
|--------|---------|------------|
| 10–384 | CSS | Все стили |
| 386–527 | HTML | Разметка страницы |
| 529–537 | Состояние | Глобальные переменные |
| 539–552 | `getSegment()` | Определяет время суток |
| 554–616 | Утилиты | Форматирование, localStorage, XSS-защита |
| 672–741 | Форма | Сохранение/сброс формы |
| 744–779 | Записи | Редактирование/удаление |
| 782–894 | CSV | Экспорт и импорт |
| 896–950 | Переключатели | Интервал, метрики, сегмент |
| 952–1007 | `renderEntries()` | Список записей + пагинация |
| 1009–1225 | `renderChart()` | SVG-график |
| 1227–1437 | `renderAvg()` | Средние + тренд |
| 1439–1446 | `renderAll()` | Точка входа |
| 1461–1490 | Тултип + resize | Интерактивность |
