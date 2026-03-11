<template>
  <div id="app">
    <h1>表白墙小程序</h1>
    <ConfessionForm @new-confession="addConfession" />
    <ConfessionList :confessions="confessions" />
    <div class="floating-hearts"></div>
  </div>
</template>

<script>
import ConfessionForm from "./components/ConfessionForm.vue";
import ConfessionList from "./components/ConfessionList.vue";

export default {
  components: { ConfessionForm, ConfessionList },
  data() {
    return {
      confessions: [],
    };
  },
  methods: {
    addConfession(confession) {
      this.confessions.unshift(confession);
    },
  },
};
</script>

<style>
/* 背景样式 */
#app {
  text-align: center;
  margin: 0 auto;
  padding: 20px;
  max-width: 600px;
  background: linear-gradient(to bottom right, #ffdde1, #ee9ca7);
  min-height: 100vh;
  font-family: "Cursive", sans-serif;
  position: relative;
  overflow: hidden;
}

h1 {
  color: #ff69b4;
  margin-bottom: 20px;
}

/* 漂浮的心形效果 */
.floating-hearts {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
}

.floating-hearts::before,
.floating-hearts::after {
  content: "❤️";
  position: absolute;
  animation: float 5s linear infinite;
  font-size: 20px;
}

.floating-hearts::before {
  top: 100%;
  left: 20%;
  animation-delay: 0s;
}

.floating-hearts::after {
  top: 100%;
  left: 70%;
  animation-delay: 2.5s;
}

/* 漂浮动画 */
@keyframes float {
  0% {
    transform: translateY(0) scale(0.8);
    opacity: 1;
  }
  100% {
    transform: translateY(-100vh) scale(1.2);
    opacity: 0;
  }
}
</style>
