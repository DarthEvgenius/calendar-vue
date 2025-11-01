<template>
  <div class="main">
    <label class="language">
      {{ translations[0]}}:
      <select v-model="selectedLanguage">
        <option value="ru">Русский</option>
        <option value="en">English</option>
      </select>
    </label>

    <Calendar
      :date="initialDate"
      :language="selectedLanguage"
      @date-selected="handleDateSelected"
    />

    <div class="selected" v-if="selectedDate">
      {{ translations[1] }}: {{ selectedDate }}
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import Calendar from './components/Calendar.vue'
import { formatDate } from './utils'

const selectedLanguage = ref<string>('en')

const initialDate = computed<string>(() => {
  return formatDate(new Date())
})

const selectedDate = ref<string | null>(initialDate.value)

const translations = computed(() => {
  if (selectedLanguage.value === 'en') {
    return ['Language', 'Date']
  }

  return ['Язык', 'Дата']
})

const handleDateSelected = (date: string): void => {
  selectedDate.value = date
  console.log('Selected date:', date)
}
</script>

<style scoped>
.main {
  padding: var(--gap);
  display: flex;
  flex-direction: column;
  gap: var(--gap);

  font-family: var(--font);
}

.language {
  display: flex;
  gap: var(--gap);
  align-items: center;

  select {
    padding: 0.5rem;
    border: var(--border);
  }
}

.selected {
  width: fit-content;
  padding: 0.5rem;
  border: var(--border);
}
</style>