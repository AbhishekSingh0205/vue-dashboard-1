<script setup>
  defineProps({
    card: Object
  })
  </script>
  
  <template>
    <div class="card" :style="{ borderBottomColor: card.borderColor }">
      <div class="heading">{{ card.heading }}</div>
  
      <div class="state">
        <span class="primary">{{ card.primaryState }}</span>
        <span class="secondary">{{ card.secondaryState }}</span>
      </div>
    </div>
  </template>
  
  <style scoped>
 .card {
  width: 170px;          
  height: 88px;
  background: #ffffff;
  border-radius: 12px;
  padding: 12px;
  border-bottom: 5px solid;
  box-shadow: 0 1px 2px rgba(0,0,0,0.05),
              0 4px 12px rgba(0,0,0,0.08);
}
  
  .heading {
    font-size: 13px;
    color: #64748b;
  }
  
  .state {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 30px;
  }
  
  .primary {
    font-size: 18px;
    font-weight: 600;
  }
  
  .secondary {
    font-size: 12px;
    color: #16a34a;
  }
  </style>
  