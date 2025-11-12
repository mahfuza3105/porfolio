<script setup>
import AppHeader from './components/Header/AppHeaderHero.vue';
import AppNavbar from './components/Header/AppNavbar.vue';
import AppServices from './components/Services/AppServices.vue';
import AppProjects from './components/Projects/AppProjects.vue';
import AppContact from './components/Contact/AppContact.vue';
import SectionWrapper from './components/SectionWrapper.vue';
</script>

<template>
 
  <AppNavbar/>
  <AppHeader/>
  <AppServices/>
  <AppProjects/>
  <AppContact/>
  <SectionWrapper/>
  

 
</template>

<style scoped>
*{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}


</style>
