<script setup lang="ts">
  import { ref } from 'vue'
  import LeftPanel from './components/LeftPanel.vue'
  import RightPanel from './components/RightPanel.vue'
  
  const elements = ['Home', 'Analytics', 'Reports', 'Tasks', 'Messages', 'Settings']
  const selectedElement = ref(0)
  
  const cardElements = [
    { heading: 'Total Sales', primaryState: '$24,500', secondaryState: '+12%', borderColor: '#22C55E' },
    { heading: 'New Users', primaryState: '1,230', secondaryState: '+8%', borderColor: '#3B82F6' },
    { heading: 'Tickets', primaryState: '78', secondaryState: 'Open', borderColor: '#F59E0B' },
    { heading: 'Bounce Rate', primaryState: '42.1%', secondaryState: '-3%', borderColor: '#EF4444' }
  ]
  
  const tasks = [
    { name: 'Design Homepage', status: 'In Progress', assignedTo: 'John Doe', dueDate: 'May 15, 2024' },
    { name: 'Update Server', status: 'Completed', assignedTo: 'Alice Smith', dueDate: 'May 10, 2024' },
    { name: 'Client Meeting', status: 'Pending', assignedTo: 'Michael Brown', dueDate: 'May 18, 2024' },
    { name: 'Write Report', status: 'In Progress', assignedTo: 'Sarah Lee', dueDate: 'May 20, 2024' }
  ]
  </script>
  
  <template>
    <div class="app">
      <LeftPanel :elements="elements" :selectedElement="selectedElement" />
      <RightPanel :cardElements="cardElements" :tasks="tasks" />
    </div>
  </template>
  
  <style>
  * {
    box-sizing: border-box;
  }
  
  body {
    margin: 0;
    font-family:
      "Inter",
      system-ui,
      -apple-system,
      BlinkMacSystemFont,
      "Segoe UI",
      sans-serif;
    background: #f1f5f9;
  }
  
  .app {
    display: flex;
    min-height: 100vh;
  }
  @media (max-width: 768px) {
    .app {
      flex-direction: column;
    }
  }
  </style>
  