<script setup lang="ts">
const year = new Date().getFullYear()
</script>

<template>
  <footer class="site-footer">
    <span class="footer-text">Theme By Csituka_D © {{ year }}</span>
  </footer>
</template>

<style scoped>
.site-footer {
  position: fixed;
  bottom: 10px;
  left: 10px;
  z-index: 100;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 8px;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  user-select: none;
}

.site-footer:hover {
  background: repeating-linear-gradient(
    -45deg,
    #FAB07A 0px, #FAB07A 8px,
    #D9CDD0 8px, #D9CDD0 16px
  );
  backdrop-filter: none;
  -webkit-backdrop-filter: none;
}

.site-footer:hover .footer-text {
  color: #222;
}

.footer-text {
  font-size: 11px;
  line-height: 1;
  transform: translateY(1px);
  color: rgba(255, 255, 255, 0.7);
}
</style>
