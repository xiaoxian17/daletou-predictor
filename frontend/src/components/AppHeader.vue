<template>
  <header class="header-wrap">
    <div class="header">
      <router-link to="/" class="brand">
        <span class="brand-text">
          <b>大乐透</b>
          <small>Data-Driven Lab</small>
        </span>
      </router-link>

      <nav class="nav">
        <router-link
          v-for="item in navs"
          :key="item.to"
          :to="item.to"
          class="nav-link"
          active-class="active"
        >
          {{ item.label }}
        </router-link>
      </nav>
    </div>
  </header>
</template>

<script setup>
const navs = [
  { to: "/", label: "首页" },
  { to: "/history", label: "历史开奖" },
  { to: "/predictions", label: "预测记录" },
  { to: "/analysis", label: "命中分析" },
  { to: "/compare", label: "模型对比" },
  { to: "/methodology", label: "方法论" },
  { to: "/about", label: "关于" },
];
</script>

<style scoped>
.header-wrap {
  position: sticky;
  top: 0;
  z-index: 20;
  padding: 12px 20px 6px;
}

.header {
  max-width: 1180px;
  margin: 0 auto;
  padding: 8px 10px 8px 20px;
  border-radius: 999px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  background: var(--glass-strong);
  backdrop-filter: blur(28px) saturate(190%);
  -webkit-backdrop-filter: blur(28px) saturate(190%);
  border: 1px solid var(--border);
  box-shadow: var(--shadow-md);
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}

.brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.15;
}

.brand-text b {
  font-size: 15px;
  font-weight: 600;
  letter-spacing: -0.02em;
  color: var(--text-1);
}

.brand-text small {
  font-size: 10.5px;
  color: var(--text-3);
  letter-spacing: 0.01em;
}

.nav {
  display: inline-flex;
  align-items: center;
  padding: 3px;
  border-radius: 999px;
  background: rgba(118, 128, 150, 0.10);
  box-shadow: inset 0 1px 2px rgba(20, 30, 55, 0.06);
  gap: 2px;
}

.nav-link {
  padding: 5px 13px;
  border-radius: 999px;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-2);
  white-space: nowrap;
  transition: all 0.2s cubic-bezier(0.22, 1, 0.36, 1);
}

.nav-link:hover {
  color: var(--text-1);
}

.nav-link.active {
  color: var(--text-1);
  font-weight: 600;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.96), rgba(248, 250, 255, 0.88));
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 1),
    0 3px 10px rgba(24, 42, 82, 0.10),
    0 1px 2px rgba(24, 42, 82, 0.05);
}

@media (max-width: 768px) {
  .header-wrap { padding: 10px 12px 4px; }
  .header { border-radius: 22px; padding: 8px 10px; gap: 10px; }
  .brand-text small { display: none; }
  .brand-text b { font-size: 14px; }
  .nav {
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    max-width: 72vw;
  }
  .nav-link { padding: 5px 10px; font-size: 12px; flex-shrink: 0; }
}
</style>
