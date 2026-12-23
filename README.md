# time-lane-grid

A JavaScript library for displaying time-based events in category rows.

- [English](#english)
- [한국어](#한국어)

## English

### Step 1: Choose how to load the library

**Location: Terminal or your HTML file** 

For a project using npm:

```sh
npm install time-lane-grid
```

Then add this import to `src/main.js` or another JavaScript entry file:

```js
import { mkTimeline } from 'time-lane-grid';
```

For a page without npm, add this import inside a module script in `index.html`:

```html
<script type="module">
  import { mkTimeline } from 'https://cdn.jsdelivr.net/gh/annie309409/time-lane-grid@main/index.js';
</script>
```

The CDN works after the repository files have been published on the `main` branch.

### Step 2: Create the chart container

**Location: `index.html`**

Add an element where the chart should appear. The `id` can be any unique value.

```html
<div id="timeline"></div>
```

> **How it is used:** `document.querySelector('#timeline')` in JavaScript selects this exact element.

### Step 3: Set the title and time axis

**Location: `src/main.js`**

Create the `options` object. `title` is the text in the first header cell; `min` and `max` set the time-axis range.

```js
const chartData = {
  options: {
    title: 'Project',
    min: 0,
    max: 23,
    category: ['Planning', 'Development']
  }
};
```

**`category` is an array of row names. Each event later matches one of these values.**

### Step 4: Set the chart style

**Location: `src/main.js`, inside `chartData.options`**

Add only the options you need:

```js
const chartData = {
  options: {
    title: 'Project',
    min: 0,
    max: 23,
    category: ['Planning', 'Development'],

    heights: 36,
    cut: 8,
    headerBg: '#263650',
    headerCol: '#ffffff',
    borderCol: '#e5e9f0',
    borderHdrCol: '#d7deeb',
    borderWidth: 1,
    borderStyle: 'solid',
    color: '#ffffff',
    fontSize: 11,
    format: '*',
    shape: ''
  },
  data: []
};
```

### Step 5: Add event data

**Location: `src/main.js`, inside `chartData.data`**

Add one object for each event. `start` and `end` must fall inside the `min` and `max` range.

```js
const chartData = {
  options: {
    title: 'Project',
    min: 0,
    max: 23,
    category: ['Planning', 'Development'],
    heights: 36,
    headerBg: '#263650',
    headerCol: '#ffffff',
    borderCol: '#e5e9f0',
    borderHdrCol: '#d7deeb',
    borderWidth: 1,
    color: '#ffffff',
    fontSize: 11
  },
  data: [
    {
      start: 1,
      end: 5,
      category: 'Planning',
      label: 'Requirements',
      backgroundColor: '#8998ff'
    },
    {
      start: 5,
      end: 10,
      category: 'Development',
      label: 'Implementation',
      backgroundColor: '#58c99d'
    }
  ]
};
```

### Step 6: Render the chart

**Location: `src/main.js` or the final line of the module script**

Pass the data and container to `mkTimeline`:

```js
const container = document.querySelector('#timeline');
mkTimeline(chartData, container);
```

Open the page in a browser or run your bundler. The chart is rendered into the `#timeline` element.

### All `options`

| Option | Type | Default or behavior | Where to set it |
| --- | --- | --- | --- |
| `title` | `string` | Text in the first header cell | `chartData.options.title` |
| `min`, `max` | `number` | Start and end values on the time axis | `chartData.options.min`, `.max` |
| `category` | `Array<string \| number>` | Row names shown in the chart | `chartData.options.category` |
| `format` | `string` | `*` is replaced by the time value, for example `'W-*'` | `chartData.options.format` |
| `heights` | `number` | Row height in pixels; default `20` | `chartData.options.heights` |
| `cut` | `number` | Pixels subtracted from event height; default `0` | `chartData.options.cut` |
| `headerBg`, `headerCol` | `string` | Header background and text colors | `chartData.options.headerBg`, `.headerCol` |
| `borderCol`, `borderHdrCol` | `string` | Grid and header border colors | `chartData.options.borderCol`, `.borderHdrCol` |
| `borderWidth` | `number` | Border width in pixels | `chartData.options.borderWidth` |
| `borderStyle` | `string` | CSS border style; default `'solid'` | `chartData.options.borderStyle` |
| `color` | `string` | Default event text color | `chartData.options.color` |
| `fontSize` | `number` | Event text size in pixels; default `12` | `chartData.options.fontSize` |
| `shape` | `string` | CSS `clip-path` value for event shapes | `chartData.options.shape` |
| `click` | `function` | Receives `(ul, eventElement)` when an event is clicked | `chartData.options.click` |

### All `data` fields

| Field | Type | Purpose |
| --- | --- | --- |
| `start`, `end` | `number` | Event start/end values; fractional values are supported |
| `category` | `string \| number` | **Row to use; must exactly match a value in `options.category`** |
| `label` | `string` | Text shown inside the event |
| `backgroundColor` | `string` | Event background color |
| `color` | `string` | Optional event text color; overrides `options.color` |

Click callback example:

```js
const handleEventClick = (ul, eventElement) => {
  console.log(eventElement.textContent);
};

chartData.options.click = handleEventClick;
```

## 한국어

### 1단계: 라이브러리를 불러옵니다

**위치: 터미널 또는 HTML 파일**

npm 프로젝트라면 터미널에서 설치합니다.

```sh
npm install time-lane-grid
```

그 다음 `src/main.js` 또는 JavaScript 진입 파일 맨 위에 라이브러리를 불러옵니다.

```js
import { mkTimeline } from 'time-lane-grid';
```

npm을 사용하지 않는 브라우저 페이지라면 `index.html`의 모듈 스크립트 안에서 jsDelivr로 불러옵니다.

```html
<script type="module">
  import { mkTimeline } from 'https://cdn.jsdelivr.net/gh/annie309409/time-lane-grid@main/index.js';
</script>
```

CDN 주소는 저장소의 `main` 브랜치에 파일을 배포한 뒤 사용할 수 있습니다.

### 2단계: 차트가 표시될 위치를 만듭니다

**위치: `index.html`**

타임라인을 보여줄 요소를 하나 추가합니다. `id`는 사용자가 원하는 고유한 값으로 지정할 수 있습니다.

```html
<div id="timeline"></div>
```

> 이 요소는 JavaScript의 `document.querySelector('#timeline')`로 찾습니다.

### 3단계: 제목과 시간 범위를 설정합니다

**위치: `src/main.js`**

`options`에 차트의 제목과 시간 축 범위를 넣습니다.

```js
const chartData = {
  options: {
    title: '프로젝트',
    min: 0,
    max: 23,
    category: ['기획', '개발']
  }
};
```

- `title`: 첫 번째 헤더 칸에 표시할 제목입니다.
- `min`: 시간 축의 시작값입니다.
- `max`: 시간 축의 끝값입니다.
- `category`: 차트의 행 이름 목록입니다. 일정의 `category`와 일치해야 합니다.

### 4단계: 차트 스타일을 설정합니다

**위치: `src/main.js`, `chartData.options` 안**

필요한 옵션만 추가하면 됩니다.

```js
const chartData = {
  options: {
    title: '프로젝트',
    min: 0,
    max: 23,
    category: ['기획', '개발'],

    heights: 36,
    cut: 8,
    headerBg: '#263650',
    headerCol: '#ffffff',
    borderCol: '#e5e9f0',
    borderHdrCol: '#d7deeb',
    borderWidth: 1,
    borderStyle: 'solid',
    color: '#ffffff',
    fontSize: 11,
    format: '*',
    shape: ''
  },
  data: []
};
```

### 5단계: 일정 데이터를 추가합니다

**위치: `src/main.js`, `chartData.data` 안**

일정마다 객체를 하나씩 추가합니다. `start`와 `end`는 3단계에서 설정한 시간 범위 안의 값이어야 합니다.

```js
const chartData = {
  options: {
    title: '프로젝트',
    min: 0,
    max: 23,
    category: ['기획', '개발'],
    heights: 36,
    headerBg: '#263650',
    headerCol: '#ffffff',
    borderCol: '#e5e9f0',
    borderHdrCol: '#d7deeb',
    borderWidth: 1,
    color: '#ffffff',
    fontSize: 11
  },
  data: [
    {
      start: 1,
      end: 5,
      category: '기획',
      label: '요구사항 정리',
      backgroundColor: '#8998ff'
    },
    {
      start: 5,
      end: 10,
      category: '개발',
      label: '기능 구현',
      backgroundColor: '#58c99d'
    }
  ]
};
```

### 6단계: 차트를 그립니다

**위치: `src/main.js` 또는 모듈 스크립트의 마지막 부분**

데이터와 차트를 넣을 요소를 `mkTimeline`에 전달합니다.

```js
const container = document.querySelector('#timeline');
mkTimeline(chartData, container);
```

브라우저에서 페이지를 열거나 번들러를 실행하면 `#timeline` 요소 안에 차트가 나타납니다.

### 모든 `options` 설명

| 옵션 | 타입 | 기본값 또는 동작 | 설정 위치 |
| --- | --- | --- | --- |
| `title` | `string` | 첫 번째 헤더 칸에 표시할 텍스트 | `chartData.options.title` |
| `min`, `max` | `number` | 시간 축의 시작값과 끝값 | `chartData.options.min`, `.max` |
| `category` | `Array<string \| number>` | 차트에 표시할 행 이름 목록 | `chartData.options.category` |
| `format` | `string` | `*`를 시간 값으로 바꿈. 예: `'W-*'` | `chartData.options.format` |
| `heights` | `number` | 행 높이(px). 기본값 `20` | `chartData.options.heights` |
| `cut` | `number` | 일정 높이에서 뺄 여백(px). 기본값 `0` | `chartData.options.cut` |
| `headerBg`, `headerCol` | `string` | 헤더 배경색과 글자색 | `chartData.options.headerBg`, `.headerCol` |
| `borderCol`, `borderHdrCol` | `string` | 본문과 헤더 테두리 색상 | `chartData.options.borderCol`, `.borderHdrCol` |
| `borderWidth` | `number` | 테두리 두께(px) | `chartData.options.borderWidth` |
| `borderStyle` | `string` | CSS 테두리 스타일. 기본값 `'solid'` | `chartData.options.borderStyle` |
| `color` | `string` | 일정의 기본 글자색 | `chartData.options.color` |
| `fontSize` | `number` | 일정 글자 크기(px). 기본값 `12` | `chartData.options.fontSize` |
| `shape` | `string` | 일정 모양을 지정하는 CSS `clip-path` 값 | `chartData.options.shape` |
| `click` | `function` | 일정 클릭 시 `(ul, eventElement)`을 전달 | `chartData.options.click` |

### 모든 `data` 필드 설명

| 필드 | 타입 | 용도 |
| --- | --- | --- |
| `start`, `end` | `number` | 일정 시작값과 끝값. 소수 사용 가능 |
| `category` | `string \| number` | <span  class="red">**일정을 표시할 행. `options.category`의 값과 자료형까지 일치** </span>|
| `label` | `string` | 일정 막대 안에 표시할 텍스트 |
| `backgroundColor` | `string` | 일정 막대의 배경색 |
| `color` | `string` | 일정 글자색. 지정하면 `options.color`보다 우선 |

클릭 콜백 예제:

```js
const handleEventClick = (ul, eventElement) => {
  console.log(eventElement.textContent);
};

chartData.options.click = handleEventClick;
```
### 차트 설정하기

`options`에 `min`, `max`, `category`를 설정하세요. 헤더와 테두리를 표시하려면 `title`, `borderCol`, `borderHdrCol`, `borderWidth`도 지정합니다. 위 예제에 전체 설정이 포함되어 있습니다.

| 옵션 | 타입 | 용도 |
| --- | --- | --- |
| `title` | `string` | 첫 번째 헤더 칸에 표시할 텍스트입니다. |
| `min`, `max` | `number` | 시간 축의 시작값과 끝값입니다. |
| `category` | `Array<string \| number>` | 차트 행의 이름 목록입니다. |
| `format` | `string` | 선택 설정입니다. `*`를 표시 값으로 바꿉니다. 예: `'W-*'`. |
| `heights` | `number` | 행 높이(px)입니다. 기본값은 `20`입니다. |
| `cut` | `number` | 이벤트 높이에서 뺄 값(px)입니다. 기본값은 `0`입니다. |
| `headerBg`, `headerCol` | `string` | 헤더 배경색과 글자색입니다. |
| `borderCol`, `borderHdrCol` | `string` | 본문과 헤더의 테두리 색상입니다. |
| `borderWidth` | `number` | 테두리 두께(px)입니다. |
| `borderStyle` | `string` | CSS 테두리 스타일입니다. 기본값은 `'solid'`입니다. |
| `color` | `string` | 이벤트의 기본 글자색입니다. |
| `fontSize` | `number` | 이벤트 글자 크기(px)입니다. 기본값은 `12`입니다. |
| `shape` | `string` | 이벤트 모양을 지정하는 CSS `clip-path` 값입니다. |
| `click` | `function` | 선택 설정입니다. 이벤트 클릭 시 `(ul, eventElement)`을 전달합니다. |

### 일정 설정하기

`data` 배열에 일정마다 객체를 하나씩 추가합니다.

| 필드 | 타입 | 용도 |
| --- | --- | --- |
| `start`, `end` | `number` | 시간 축에서 일정이 시작하고 끝나는 값입니다. |
| `category` | `string \| number` | **일정을 표시할 행입니다. `options.category`의 값과 자료형까지 일치해야 합니다.** |
| `label` | `string` | 일정 막대 안에 표시할 텍스트입니다. |
| `backgroundColor` | `string` | 일정 막대의 배경색입니다. |
| `color` | `string` | 선택 설정인 일정 글자색입니다. 지정하면 `options.color`보다 우선합니다. |

`start`와 `end`에는 소수도 사용할 수 있습니다. 일정을 클릭했을 때 동작을 지정하려면 아래 콜백을 `options`에 `click: handleEventClick`로 추가하세요.

```js
const handleEventClick = (ul, eventElement) => {
  console.log(eventElement.textContent);
};
```
