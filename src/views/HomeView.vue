<template>
  <div class="home">
    <MiLogin></MiLogin>
  </div>
</template>

<script>
// @ is an alias to /src
import MiLogin from '@/components/MiLogin.vue';
export default {
  name: 'HomeView',
  components: {
    MiLogin
  }
}
</script>
