<script setup>
import {useI18n} from "vue-i18n";

const {t} = useI18n();
</script>

<template>
<div class ="grid bg-prymary mt-4 p-4 aling-content start">
  <div class="col-12 ml-3 aling-items-center justify-content-center">
    <p>Copyright &copy; 2026. ACME Studios</p>
  </div>
  <div class="col-12 ml-3 mt-3 aling-items-center justify-content-center ">
    <p>
      {{t('authoring-phrase,into')}} <i class="pi pi=heart"/>
      {{t('authoring-phraase.use')}} <a href="https://primevue.org" target="_blank">PrimeVue</a>
      {{t('autgoring-phrase.author',{brand:'ACME Studios'})}}
    </p>
    <p>
      {{t('footer.powered-by')}} <a href="https://www.newsapi.org">NewsAPI.org</a>
      {{t('footer.and')}} <a href="https://logo.dev">Logo.dev Logo API</a>
    </p>
  </div>
</div>
</template>

<style scoped>

</style>