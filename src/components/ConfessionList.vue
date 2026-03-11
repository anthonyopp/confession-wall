<template>
    <div class="list-container">
      <h2>表白墙</h2>
      <ul>
        <li v-for="(confession, index) in confessions" :key="index">
          <p><strong>{{ confession.nickname }}</strong> 于 {{ formatDate(confession.date) }} 说：</p>
          <p>{{ confession.message }}</p>
        </li>
      </ul>
    </div>
  </template>
  
  <script>
  export default {
    props: ["confessions"],
    methods: {
      formatDate(value) {
        const date = new Date(value);
        return date.toLocaleString();
      },
    },
  };
  </script>
  
  <style scoped>
.list-container {
  margin: 20px;
  padding: 20px;
  background-color: rgba(255, 255, 255, 0.9);
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}
li {
  margin-bottom: 20px;
  font-family: "Cursive", sans-serif;
  color: #555;
}
</style>

  