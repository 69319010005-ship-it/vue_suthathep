<template>
  <div class="main-wrapper">
    <h1>สวัสดีสมาชิก</h1>
    <form @submit="alert_data">
      <div class="form-group">
        <label>ชื่อ:</label>
        <input type="text" v-model="namebox" placeholder="กรอกชื่อ" />
      </div>

      <div class="form-group">
        <label>นามสกุล:</label>
        <input type="text" v-model="lastnamebox" placeholder="กรอกนามสกุล" />
      </div>

      <div class = "form-group" > 
          <button type="submit">click</button>

      </div>

    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const namebox = ref('')
const lastnamebox = ref('')
const alert_data = () => {
alert('ยินดีต้อนรับ คุณ'+ namebox.value + '' + lastnamebox.value);

}
</script>

<style scoped>
.main-wrapper {
  width: 1200px;
  padding: 20px;
  margin: 0 auto;
  background-color: aquamarine;
}
h1 {
  font-size: larger;
  color: blue;
}
.form-group {
  margin-bottom: 15px; 
}
.form-group label {
  display: inline-block;
  width: 70px;
}
</style>