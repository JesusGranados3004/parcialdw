<template>
  <div class="inicio">
    <Menu></Menu>
  </div>
</template>

<script>
// @ is an alias to /src
import MiMenu from '@/components/MiMenu.vue';
export default {
  name: 'HomeView',
  components: {
    MiMenu
  }
}
</script>