<template>
  <div class="nwrapper shimmer">
    <div class="ntop_frame_left">
      <div v-for="n in 4" :key="'top-left-' + n" class="shimmer-field">
        <div class="shimmer-label"></div>
        <div class="shimmer-input"></div>
      </div>
    </div>
    <div class="ntop_frame_right">
      <div v-for="n in 2" :key="'top-right-' + n" class="shimmer-button"></div>
    </div>
  </div>
</template>

<style scoped>
/* Container layout same as nwrapper */
.nwrapper.shimmer {
  padding: 10px;
  background-color: var(--hf-bg);
  border-radius: 5px;
  margin: 5px;
  box-shadow: var(--active-shadow);
  display: flex;
  align-items: center;
  gap: 10px;
}

.ntop_frame_left {
  width: 70%;
  display: flex;
  flex-wrap: wrap;
  padding: 5px;
  gap: 10px;
}

.ntop_frame_right {
  flex: 1;
  padding: 5px;
  gap: 10px;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
}

/* Shimmer base effect */
@keyframes shimmerAnimation {
  0% {
    background-position: -200px 0;
  }
  100% {
    background-position: calc(200px + 100%) 0;
  }
}

.shimmer-field {
  display: flex;
  flex-direction: column;
  gap: 4px;
  width: 150px;
}

.shimmer-label,
.shimmer-input,
.shimmer-button {
  border-radius: 6px;
  background: linear-gradient(
    90deg,
    var(--shimmer-base) 25%,
    var(--shimmer-highlight) 50%,
    var(--shimmer-base) 75%
  );
  background-size: 200% 100%;
  animation: shimmerAnimation 1.5s infinite;
}

.shimmer-label {
  width: 60%;
  height: 10px;
}

.shimmer-input {
  width: 150px;
  height: 28px;
}

.shimmer-button {
  width: 80px;
  height: 28px;
}
</style>
