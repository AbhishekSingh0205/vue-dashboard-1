<script setup>
  import Header from './Header.vue'
  import Cards from './Cards.vue'
  import { ref, computed } from 'vue'
  
  const props = defineProps({
    cardElements: {
      type: Array,
      required: true
    },
    tasks: {
      type: Array,
      required: true
    }
  })
  
  const search = ref('')
  
  const filteredTasks = computed(() =>
    props.tasks.filter(task =>
      task.name.toLowerCase().includes(search.value.toLowerCase())
    )
  )
  </script>
  
  <template>
    <div class="right-panel">
      <Header />
      <div class="right-panel-body">
        <div class="cards">
          <Cards v-for="card in cardElements" :key="card.heading" :card="card" />
        </div>
  
        <div class="chart">
          <h3 class="section-title">Sales Overview</h3>
          <img src="../assets/chartImage.png" alt="Sales Chart" class="chart-img"/>
        </div>
  
        <div class="bottom">
          <div class="task-table">
            <div class="table-header">
              <button class="add-btn">+ Add Task</button>
              <input v-model="search" placeholder="Search..." class="search" />
            </div>
  
            <table>
              <thead>
                <tr>
                  <th>Task Name</th>
                  <th class="center">Status</th>
                  <th>Assigned To</th>
                  <th>Due Date</th>
                  <th></th>
                </tr>
              </thead>
  
              <tbody>
                <tr v-for="task in filteredTasks" :key="task.name">
                  <td class="link">{{ task.name }}</td>
  
                  <td class="center">
                    <span
                      :class="[
                        'status',
                        task.status.replace(' ', '').toLowerCase()
                      ]"
                    >
                      {{ task.status }}
                    </span>
                  </td>
  
                  <td>{{ task.assignedTo }}</td>
                  <td>{{ task.dueDate }}</td>
                  <td class="dots">⋯</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <style scoped>
  .right-panel {
    flex: 1;
  }
  .right-panel-body {
    padding: 20px;
    background: #f1f5f9;
  }
  
  .cards {
  display: flex;
  gap: 16px;
  margin-bottom: 20px;
}
.chart-img{
  max-width: 90%;
}
  .chart {
    background: #ffffff;
    border-radius: 12px;
    padding: 16px;
    margin-bottom: 20px;
    box-shadow:
      0 1px 2px rgba(0, 0, 0, 0.05),
      0 4px 12px rgba(0, 0, 0, 0.08);
  }
  
  .section-title {
    font-size: 16px;
    font-weight: 600;
    margin-bottom: 12px;
  }
  
  .task-table {
    background: #ffffff;
    border-radius: 12px;
    padding: 16px;
    box-shadow:
      0 1px 2px rgba(0, 0, 0, 0.05),
      0 4px 12px rgba(0, 0, 0, 0.08);
  }
  
  .table-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 12px;
  }
  
  .add-btn {
    background: #2563eb;
    color: #ffffff;
    border: none;
    padding: 8px 14px;
    border-radius: 8px;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
  }
  
  .search {
    padding: 8px 10px;
    border-radius: 8px;
    border: 1px solid #e5e7eb;
    font-size: 14px;
  }
  
  table {
    width: 100%;
    border-collapse: collapse;
  }
  
  thead {
    background: #f8fafc;
  }
  
  th {
    font-size: 13px;
    font-weight: 600;
    color: #64748b;
    text-align: left;
    padding: 12px;
  }
  
  td {
    font-size: 14px;
    padding: 12px;
    text-align: left;
  }
  
  tbody tr {
    border-bottom: 1px solid #e5e7eb;
  }
  
  .center {
    text-align: center;
  }
  
  .link {
    color: #2563eb;
    font-weight: 500;
    cursor: pointer;
  }
  
  .status {
    font-size: 12px;
    padding: 4px 12px;
    border-radius: 999px;
    font-weight: 500;
    display: inline-block;
  }
  
  .inprogress {
    background: #16a34a;
    color: #ffffff;
  }
  
  .completed {
    background: #16a34a;
    color: #ffffff;
  }
  
  .pending {
    background: #f59e0b;
    color: #ffffff;
  }
  
  .dots {
    font-size: 20px;
    color: #94a3b8;
    cursor: pointer;
  }
  @media (max-width: 768px) {
  .right-panel {
    width: 100vw;
  }
}
  @media (max-width: 768px) {
    .cards {
      display: flex;
      flex-wrap: wrap;              
      justify-content: center;      
      gap: 12px;
    }

    .cards > * {
      flex: 0 0 170px;              
    }
  }
  </style>
  