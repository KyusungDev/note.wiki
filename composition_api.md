# Vue.js 3 Composition API

## Vue.js 3 진행상황
암스테르담 Vue.js 컨퍼런스에서 1Q 말에 출시할 예정이고, 2Q 말에 최종 버전을 발표할 예정이라고 발표했습니다.

### 중요한 변경 사항
- Composition API
- Portals
- Fragments
- v-model API
- Suspense
- Typescript 지원

> [Vue.js Conference - Amsterdam 2020](https://marc.dev/blog/vue-js-amsterdam-2020)

## Composition API (현재 [v0.5.0](https://github.com/vuejs/composition-api))
Vue.js 3에 도입되는 컴포넌트 로직을 유연하게 구성할 수 있는 API 모음입니다.  
기존의 Options API를 사용하여 여러 혼재된 논리 구조를 분리하고 재사용 가능하게 하는것이 목적입니다.  
![Untitled 1](https://user-images.githubusercontent.com/6733004/77392084-854f7b00-6ddd-11ea-842a-8ad2d23f791c.png)

> We acknowledge the creativity of React Hooks, and it is a major source of inspiration for this proposal. (우리는 React Hooks의 창의성을 인정하며, 이 제안의 주요 영감원이다.)


### 기본 예제
```vue
<template>
  <button @click="increment">
    Count is: {{ state.count }}, double is: {{ state.double }}
  </button>
</template>

<script>
import { reactive, computed } from 'vue'

export default {
  setup() {
    const state = reactive({
      count: 0,
      double: computed(() => state.count * 2)
    })

    function increment() {
      state.count++
    }

    return {
      state,
      increment
    }
  }
}
</script>
```

### Reactive State와 Side Effects
반응형 상태와 부수효과를 만드는 방법입니다.  
`watchEffect`는 함수를 즉시 실행하고, 사용한 모든 반응 상태 속성을 종속성으로 추가하여 추적합니다.  
`state.count`가 변경되면 내부 함수가 다시 실행됩니다.

```js
import { reactive, watchEffect } from 'vue'

const state = reactive({
  count: 0
})

watchEffect(() => {
  document.body.innerHTML = `count is ${state.count}`
})
```

> reactive는 Vue 2.x API에 있는 Vue.observable()과 동일합니다.

### `computed`
`computed`로 다른 상태에 의존하는 계산된 속성을 만들 수 있습니다.  
다만 `reactive`와 다르게 `computed`는 `ref`를 사용하기 때문에, `.value`를 통해 값을 접근해야 합니다.

```js
const double = computed(() => state.count * 2)

watchEffect(() => {
  console.log(double.value)
}) // -> 0

state.count++ // -> 2
```

### `ref`
`ref`를 사용해서 일반 가변 참조를 만들 수 있습니다.  
`ref`를 사용하면 `.value`를 통해 값을 접근해야 합니다.

```js
import { ref, watch } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}

```

### 컴포넌트내에서 사용하기
기본적으로 Composition API는 컴포넌트 컨텍스트 외부에서 사용할수 있고, 컴포넌트 인스턴스에서 사용할 수도 있습니다.  
컴포넌트 내부에서는 `setup()` 함수에서 초기화 부분을 선언합니다. `setup()` 함수는 `beforeCreate` 이전에 호출됩니다.

```vue
<template>
  <button @click="increment">
    Count is: {{ state.count }}, double is: {{ state.double }}
  </button>
</template>

<script>
import { reactive, computed } from 'vue'

export default {
  setup() {
    const state = reactive({
      count: 0,
      double: computed(() => state.count * 2)
    })

    function increment() {
      state.count++
    }

    return {
      state,
      increment
    }
  }
}
</script>
```

### Lifecycle Hooks
상태 변화에 따라 부수효과를 적용하는 것은 `watchEffect`와 `watch` API를 사용하고, 기존의 라이프 사이클 훅은 `onXXX` API 형태로 사용할 수 있습니다.


- beforeCreate -> `use setup()`
- created -> `use setup()`
- beforeMount -> `onBeforeMount`
- mounted -> `onMounted`
- beforeUpdate -> `onBeforeUpdate`
- updated -> `onUpdated`
- beforeDestroy -> `onBeforeUnmount`
- destroyed -> `onUnmounted`
- errorCaptured -> `onErrorCaptured`

__새로 추가된 항목__
- onRenderTracked
- onRenderTriggered


### 반응성 손실문제


### 논리 추출 및 재사용


## vue-hooks
재사용 로직을 분리하여 모아놓은 vue-hooks 라이브러리  
https://github.com/u3u/vue-hooks

## 참고
- https://github.com/vuejs/composition-api
- https://vue-composition-api-rfc.netlify.com/api.html#setup
- https://velog.io/@bluestragglr/Vue3-%EB%AC%B4%EC%97%87%EC%9D%B4-%EB%B0%94%EB%80%8C%EB%82%98%EC%9A%94
- https://codevkr.tistory.com/102
- https://chodragon9.github.io/blog/composition-api-rfc-summary/#composition-api%EB%9E%80
- https://labs.thisdot.co/blog/vue-3-composition-api-do-you-really-need-it

리액트와 비교
- https://blog.logrocket.com/how-to-build-applications-with-vues-composition-api/
- https://dev.to/voluntadpear/comparing-react-hooks-with-vue-composition-api-4b32

암스테르담 2020
- https://marc.dev/blog/vue-js-amsterdam-2020

Vue3 소개
- https://velog.io/@bluestragglr/Vue3-%EB%AC%B4%EC%97%87%EC%9D%B4-%EB%B0%94%EB%80%8C%EB%82%98%EC%9A%94
