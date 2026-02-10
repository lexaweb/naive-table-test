<template>
  <div id="app">
    <n-config-provider :theme="theme" :theme-overrides="themeOverrides" :locale="ruRU" :date-locale="dateRuRU">
      <n-message-provider>
        <div class="app-container">
          <main class="app-main">
            <EditableTable />
          </main>
        </div>
      </n-message-provider>
    </n-config-provider>
  </div>
</template>

<script setup lang="ts">
import { NConfigProvider, NMessageProvider } from 'naive-ui'
import { ruRU, dateRuRU } from 'naive-ui'
import EditableTable from './components/EditableTable.vue'

const theme = null

const themeOverrides = {
  common: {
    primaryColor: '#2080f0',
    primaryColorHover: '#4098fc',
    primaryColorPressed: '#1060c9'
  },
  DataTable: {
    thColor: '#f8f9fa',
    thColorHover: '#f1f3f5',
    tdColorHover: '#f8f9fa'
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  background-color: #f5f7fa;
  min-height: 100vh;
}

.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.app-main {
  flex: 1;
  padding: 20px;
}

</style>