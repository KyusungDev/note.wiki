# Vue.js 3 Composition API


## Vue.js 3 진행 상황
1Q 말에 출시할 예정, 2Q 말에 최종 버전을 발표할 예정.

### 중요한 변경 사항
- Composition API
- Portals
- Fragments
- v-model API
- Suspense
- Typescript 지원

> [Vue.js Conference - Amsterdam 2020](https://marc.dev/blog/vue-js-amsterdam-2020)

## Composition API
컴포넌트 로직을 유연하게 구성할 수 있는 API

> We acknowledge the creativity of React Hooks, and it is a major source of inspiration for this proposal.  
> 우리는 React Hooks의 창의성을 인정하며, 이 제안의 주요 영감원이다.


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
