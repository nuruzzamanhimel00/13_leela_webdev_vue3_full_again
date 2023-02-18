<template>
  <div>
        <h2>FUll name: {{ fullName }} </h2>
        <input type="text" v-model="firstName" > &nbsp;
        <input type="text" v-model="lastName" > ;
        <br>
        <br>
        <h1>Age: {{ age }} </h1>
        <button @click="onUpdateAge">Update Age</button>
        <br>
      Channel name is : {{ channelName }}
      <h1>User Details:</h1>
      <p>name: {{userDetais.name}}</p>
      <p>age: {{userDetais.age}}</p>
     <button @click.prevent="onChangeName">Change name</button>
    
   
  </div>
</template>

<script>

import {ref, reactive, isRef, isReactive, computed, watch } from 'vue'


export default {

    setup(){
        let name = ref("Md Nuruzzaman Himel");
        let firstName = ref('');
        let lastName = ref('');
        let age=ref(30);

        // let userDetais = ref({
        //     name: 'Himel',
        //     age: 30
        // });
        let userDetais = reactive({
            name: 'Himel',
            age: 30
        });
        
        const fullName = computed(()=>{
            return firstName.value+ ' '+lastName.value;
        });
        //watch
        // watch(age, (newValue, oldValue)=>{
        //     console.log(newValue, oldValue);
        // })
        watch([age, firstName, fullName], (newValue, oldValue)=>{
            console.log(newValue, oldValue);
        })

        console.log(isRef(name));
        console.log(isReactive(userDetais));

        function onChangeName(){
            userDetais.name = "Modified name Himel"; 
        }

        function onUpdateAge(){
            age.value = age.value + 1;
        }
    
        return {
            channelName: name,
            userDetais,
            onChangeName,
            fullName,
            firstName,
            lastName,
            age,
            onUpdateAge
        }
    },
    


//   name: 'App',
//   data(){
//     return{
//       channelName : 'Nuruzzaman Himel'
//     }
//   },
//   mounted(){
//     setTimeout(()=>{
//       this.channelName = 'Himel'
//     },3000)
//   },
//   components: {
    
//   }
}
</script>

<style>

</style>
