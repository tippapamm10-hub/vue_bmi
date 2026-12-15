<script setup>
import{ ref } from 'vue'

const weight = ref()
const height = ref()
const bmi = ref()
function calculate(){
  bmi.value = weight.value / ((height.value/100) * (height.value/100))
  console.log(bmi.value)
}
</script>

<template>
  <h1>โปรแกรมคำนวน BMI V1.0</h1>
  กรุณากรอกน้ำหนัก:
  <input type="text" v-model="weight"><br>
  กรุณากรอกส่วนสูง:
  <input type="text" v-model="height"><br>
  <button @click="calculate">คำนวน</button>

  <h1>{{ bmi }}</h1>
</template>