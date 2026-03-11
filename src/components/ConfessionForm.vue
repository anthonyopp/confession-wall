<template>
    <div class="form-container">
      <h2>发布表白</h2>
      <form @submit.prevent="submitConfession">
        <input
          v-model="nickname"
          type="text"
          placeholder="昵称"
          required
        />
        <textarea
          v-model="message"
          placeholder="表白内容"
          required
        ></textarea>
        <button type="submit">发送表白</button>
      </form>
    </div>
  </template>
  
  <script>
  export default {
    data() {
      return {
        nickname: "",
        message: "",
      };
    },
    methods: {
      submitConfession() {
        if (this.nickname && this.message) {
          this.$emit("new-confession", {
            nickname: this.nickname,
            message: this.message,
            date: new Date(),
          });
          this.nickname = "";
          this.message = "";
        }
      },
    },
  };
  </script>
  
  <style scoped>
.form-container {
  margin: 20px;
  padding: 20px;
  background-color: rgba(255, 255, 255, 0.8);
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

form input,
form textarea {
  display: block;
  width: 95%;
  margin: 10px 0;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

button {
  padding: 10px 20px;
  background: linear-gradient(to right, #ff758c, #ff7eb3);
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  transition: transform 0.2s ease-in-out;
}

button:hover {
  transform: scale(1.1);
}
</style>
