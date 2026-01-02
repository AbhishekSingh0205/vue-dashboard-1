<script setup></script>

<template>
  <div class="header">
    <div class="left"></div>

    <div class="right">
      <img src="../assets/bell.png" alt="notifications" class="icon" />
      <span class="avatar">A</span>
    </div>
  </div>
</template>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  background: rgba(256, 256, 256, 0.7);
  width: 100%;
  height: 60px;
  padding-right: 30px;
}

.right {
  display: flex;
  align-items: center;
  gap: 14px;
}

.icon {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.avatar {
  width: 32px;
  height: 32px;
  background: #0b1220;
  color: white;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-weight: 600;
}
</style>
