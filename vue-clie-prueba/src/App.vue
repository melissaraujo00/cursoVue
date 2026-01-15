<template>
<form @submit.prevent="enviar" class="form">
  <input-component-vue 
    name="usuario" 
    :rules="{ required: true, min:5}"
    :value="usuario.value"
    @update="update"
    type="text"
  />

  <input-component-vue 
    name="Password" 
    :rules="{ required: true, min:10}"
    :value="password.value"
    type="password"
    @update="update"
  />
  <button-component 
    color="white" 
    background="darkslateblue" 
    :disabled="!valid"

  />
</form>
  
  
</template>

<script>

import ButtonComponent from './components/ButtonComponent.vue';
import InputComponentVue from './components/InputComponent.vue';

export default {
  name: 'App',
  components: {
    ButtonComponent,
    InputComponentVue
  },
  data(){
    return{
      usuario:{
        value: '',
        valid: false
      },
      password:{
        value: '',
        valid: false
      }
    }
  },
  computed:{
    valid(){
      return this.usuario. valid && this.password.valid
    }
  },
  methods:{
    enviar(){
      console.log('Enviar');
      
    },
    update(payload){
      this[payload.name.toLowerCase()] = {
        value: payload.value,
        valid: payload.valid
      };
      
    }
  }
}
</script>

<style>

body{
  font-family: Arial, Helvetica, sans-serif;
}
.form{
  max-width: 400px;
  width: 400px;
}

</style>
