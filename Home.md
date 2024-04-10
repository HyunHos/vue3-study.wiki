# Vue3 Wiki

### 프로그레시브 프레임워크
사용 사례에 따라 Vue를 다양한 방식으로 사용할 수 있습니다
* 빌드 과정 없이 정적 HTML에 적용
* 모든 페이지에 웹 컴포넌트로 추가
* 싱글 페이지 어플리케이션 (SPA: Single-Page Application)
* Fullstack / 서버 사이드 렌더링 (SSR: Server-Side-Rendering)
* Jamstack / 정적 사이트 생성 (SSG: Static-Site-Generation)
* 데스크톱, 모바일, WebGL 또는 터미널을 대상으로 하는 경우

이에 대해 자세히 설명된 [Vue 사용 방법](https://ko.vuejs.org/guide/extras/ways-of-using-vue)을 살펴보세요.
<br>

### 싱글 파일 컴포넌트 
HTML과 유사한 [싱글 파일 컴포넌트](https://ko.vuejs.org/guide/scaling-up/sfc)(Single-File Component: SFC, *.vue 파일이라고도 함)라는 파일 형식을 사용하여 Vue 컴포넌트를 작성합니다. Vue SFC는 이름에서 알 수 있듯이 컴포넌트의 논리(JavaScript), 템플릿(HTML) 및 스타일(CSS)을 하나의 파일에 캡슐화합니다. 
```vue
<template>
...
</template>

<script>
...
</script>

<style>
...
</style>
```


### API 스타일

#### 옵션 API
```vue
<script>
export default {
  // data()에서 반환된 속성들은 반응적인 상태가 되어
  // `this`에 노출됩니다.
  data() {
    return {
      count: 0
    }
  },

  // methods는 속성 값을 변경하고 업데이트 할 수 있는 함수.
  // 템플릿 내에서 이벤트 헨들러로 바인딩 될 수 있음.
  methods: {
    increment() {
      this.count++
    }
  },

  // 생명주기 훅(Lifecycle hooks)은 컴포넌트 생명주기의
  // 여러 단계에서 호출됩니다.
  // 이 함수는 컴포넌트가 마운트 된 후 호출됩니다.
  mounted() {
    console.log(`숫자 세기의 초기값은 ${ this.count } 입니다.`)
  }
}
</script>

<template>
  <button @click="increment">숫자 세기: {{ count }}</button>
</template>
```
#### 컴포지션 API
```vue
<script setup>
import { ref, onMounted } from 'vue'

// 반응적인 상태의 속성
const count = ref(0)

// 속성 값을 변경하고 업데이트 할 수 있는 함수.
function increment() {
  count.value++
}

// 생명 주기 훅
onMounted(() => {
  console.log(`숫자 세기의 초기값은 ${ count.value } 입니다.`)
})
</script>

<template>
  <button @click="increment">숫자 세기: {{ count }}</button>
</template>
```

### 앱 생성
```js
import { createApp } from 'vue'
// 싱글 파일 컴포넌트에서 최상위 컴포넌트 앱을 가져옵니다.
import App from './App.vue'

const app = createApp(App);
app.mount('#app');
```
* 모든 앱에는 다른 컴포넌트를 자식으로 포함할 수 있는 "최상위 컴포넌트"가 필요합니다.
* 앱 인스턴스는 .mount() 메서드가 호출될 때까지 아무 것도 렌더링하지 않습니다.

### 앱 환경설정
앱 인스턴스는 몇 가지 앱 레벨의 옵션을 구성할 수 있는 .config 객체를 노출합니다. 
```js
app.config.errorHandler = (err) => {
  /* 에러 처리 */
}
```
앱 인스턴스는 앱 범위의 에셋을 등록하기 위한 몇 가지 방법도 제공합니다. 예를 들어 컴포넌트 등록:
```js
app.component('TodoDeleteButton', TodoDeleteButton)
```

> 앱을 마운트하기 전에 앱의 모든 환경설정을 적용했는지 확인하세요!

### 디렉티브
[디렉티브](https://ko.vuejs.org/api/built-in-directives)는 Vue에서 제공하는 특수한 속성임을 나타내기 위해 접두사 v-를 사용하며, 렌더링된 DOM에 특별한 반응적 동작을 적용합니다. 

* v-html : html 출력
* v-bind : 속성 바인딩
  ```js
  // 단축 문법 'v-bind' 생략 
  <div :id="dynamicId"></div>
  ```
* v-if : 
* v-on : DOM 이벤트 수신
  ```js
  // 단축 문법 'v-on' @으로 변경
  <a @click="doSomething"> ... </a>
  ```
* 

### 동적인 인자
```js
// attributeName 속성값이 "href"인 경우, 이 바인딩은 v-bind:href와 같습니다.
<a v-bind:[attributeName]="url"> ... </a>

// eventName의 값이 "focus"인 경우, 이 바인딩은 v-on:focus와 같습니다.
<a v-on:[eventName]="doSomething"> ... </a>
```

> 동적인 인자는 null 또는 문자열로 평가되어야 합니다. 값이 null일 경우, 바인딩을 명시적으로 제거합니다.

> 브라우저가 속성 이름을 소문자로 강제 변환하므로 대문자로 키 이름을 지정하는 것도 피해야 합니다:

### 수식어
수식어는 점(.)으로 시작하는 특수한 접미사로, 디렉티브가 특별한 방식으로 바인딩되어야 함을 나타냅니다. 예를 들어 .prevent 수식어는 트리거된 이벤트에서 event.preventDefault()를 호출하도록 v-on 디렉티브에 지시합니다.
```html
<form @submit.prevent="onSubmit">...</form>
```

> 디렉티브 문법을 시각화한 것입니다.
![alt text](image.png)

### 반응형 상태 선언

`<script setup>`에서 선언된 최상위 수준 가져오기, 변수 및 함수는 동일한 컴포넌트의 템플릿에서 자동으로 사용할 수 있습니다. 템플릿을 동일한 범위에서 선언된 JavaScript 함수로 생각하십시오. 자연스럽게 함께 선언된 모든 항목에 액세스할 수 있습니다.
```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}
</script>

<template>
  <button @click="increment">
    {{ count }}
  </button>
</template>
```

### 왜 Refs 입니까?
템플릿에서 ref를 사용하고 나중에 ref의 값을 변경하면, Vue는 자동으로 이 변경을 감지하고 DOM을 적절하게 업데이트합니다.

컴포넌트가 처음 렌더링될 때, Vue는 렌더링 과정에서 사용된 모든 ref를 추적합니다. 나중에 ref가 변경되면, 이를 추적하는 컴포넌트에 대해 재렌더링을 트리거합니다.

### 추가적인 Ref 언래핑 세부 사항

##### Reactive 객체 프로퍼티

```js
const count = ref(0)
const state = reactive({
  count
})

console.log(state.count) // 0

state.count = 1
console.log(count.value) // 1

const otherCount = ref(2)

// 기존 ref는 이제 state.count에서 참조가 끊어집니다. 
state.count = otherCount
console.log(state.count) // 2
console.log(count.value) // 1
```

##### 템플릿에서 래핑 해제 시 주의 사항
```js
const count = ref(0)
{{ count + 1 }}  // 정상 작동

const object = { id: ref(1) }
{{ object.id + 1 }} // 작동불가

const { id } = object
{{ id + 1 }} // 정상작동
```


### 계산된 속성
```js
const author = reactive({
  name: 'John Doe',
  books: [
    'Vue 2 - Advanced Guide',
    'Vue 3 - Basic Guide',
    'Vue 4 - The Mystery'
  ]
})

<p>책을 가지고 있다:</p>
<span>{{ author.books.length > 0 ? 'Yes' : 'No' }}</span>
```
반응형 데이터를 포함하는 복잡한 논리의 경우, 계산된 속성을 사용하는 것이 좋습니다.
```js
<script setup>
import { reactive, computed } from 'vue'

const author = reactive({
  name: 'John Doe',
  books: [
    'Vue 2 - Advanced Guide',
    'Vue 3 - Basic Guide',
    'Vue 4 - The Mystery'
  ]
})

// 계산된 ref
const publishedBooksMessage = computed(() => {
  return author.books.length > 0 ? 'Yes' : 'No'
})
</script>

<template>
  <p>책을 가지고 있다:</p>
  <span>{{ publishedBooksMessage }}</span>
</template>
```

### 계산된 캐싱 vs 메서드
```js
<p>{{ calculateBooksMessage() }}</p>

// 컴포넌트 내에서
function calculateBooksMessage() {
  return author.books.length > 0 ? 'Yes' : 'No'
}
```
결과적으로 두 가지 접근 방식은 실제로 완전히 동일합니다. 
 하지만 계산된 속성은 **author.books가 변경되지 않은 한** 여러 곳에서 publishedBooksMessage에 접근할 경우, getter 함수를 다시 실행하지 않고 **이전에 계산된 결과를 즉시 반환합니다.**


 ### Class 와 Style 바인딩

 ##### 객체로 바인딩 하기
 데이터 속성의 truthiness에 의해 클래스의 존재 여부가 결정됩니다.

 ```js
 const isActive = ref(true)
 const hasError = ref(false)
 
 <div
  class="static"
  :class="{ active: isActive, 'text-danger': hasError }"
></div>

 // 아래와 같이 적용
 <div class="static active"></div>
 ```

바인딩된 객체는 인라인일 필요가 없습니다.
```js
const classObject = reactive({
  active: true,
  'text-danger': false
})

<div :class="classObject"></div>
```

객체를 반환하는 계산된 속성에 바인딩할 수도 있습니다. 
```js
const isActive = ref(true)
const error = ref(null)

const classObject = computed(() => ({
  active: isActive.value && !error.value,
  'text-danger': error.value && error.value.type === 'fatal'
}))

<div :class="classObject"></div>
```

##### 배열로 바인딩 하기