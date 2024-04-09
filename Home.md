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