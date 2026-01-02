<script setup>
  defineProps({
    elements: Array,
    selectedElement: Number
  })
  </script>
  
  <template>
    <div class="left-panel">
      <div class="dashboard">Dashboard</div>
  
      <div>
        <div
          v-for="(element, idx) in elements"
          :key="element"
          :class="['menu-item', idx === selectedElement && 'active']"
        >
          {{ element }}
        </div>
      </div>
  
      <div class="bottom">
        <div class="menu-item">Logout</div>
        <div class="menu-item muted">Help</div>
      </div>
    </div>
  </template>
  
  <style scoped>
  .left-panel {
    width: 300px;
    background: #0f172a;
    color: #f1f5f9;
    display: flex;
    flex-direction: column;
    padding: 16px 0;
  }
  
  .dashboard {
    font-size: 20px;
    font-weight: 700;
    padding: 0 20px 20px;
  }
  
  .menu-item {
    font-size: 14px;
    padding: 10px 20px;
    cursor: pointer;
    color: #94a3b8;
    border-radius: 8px;
  }
  
  .active {
    background: #1e40af;
    color: #fff;
  }
  
  .bottom {
    margin-top: auto;
  }
  
  .muted {
    opacity: 0.7;
  }
  @media (max-width: 768px) {
    .left-panel {
      display: none;
    }
  }
  </style>
  