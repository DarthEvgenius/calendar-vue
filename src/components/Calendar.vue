<template>
    <div class="calendar">
        <div class="calendar__header">
            <button @click="toPreviousMonth" class="button button-prev" />

            <div class="calendar__header-dates">
                <span>{{ getMonthName(currentMonth) }}</span>

                <span>{{ currentYear }}</span>
            </div>

            <button @click="toNextMonth" class="button button-next" />
        </div>

        <div class="calendar__weekdays">
            <div
                v-for="day in weekDaysNames"
                :key="day"
                class="calendar__weekday"
            >
                {{ day }}
            </div>
        </div>

        <div class="calendar__grid">
            <div
                v-for="(date, index) in calendarDates"
                :key="date.toDateString()"
                :class="[
                    'calendar__grid-day',
                    {
                        'selected': isSelected(date),
                        'not-current-month': date.getMonth() !== currentMonth
                    }
                ]"
                @click="selectDate(date)"
            >
                <span>{{ date.getDate() }}</span>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import { computed, ref, watch, onMounted } from 'vue'
import { DATE_NAMES, type IDateNames, type IDateNamesMap } from '@/constants/dateNames'
import { formatDate } from '@/utils'


const props = withDefaults(defineProps<{
    date?: string | null
    language?: string
}>(), {
    date: null,
    language: 'en'
})

const emit = defineEmits<{
    'date-selected': [date: string]
}>()

const selectedDate = ref<Date | null>(null)
const currentMonth = ref<number>(new Date().getMonth())
const currentYear = ref<number>(new Date().getFullYear())


const currentDateNames = computed((): IDateNames => {
    return DATE_NAMES[props.language] || DATE_NAMES.en
})

const weekDaysNames = computed((): string[] => {
    return currentDateNames.value.weekDays
})

/** Возвращает массив с датами, которые будут отображаться в календаре */
const calendarDates = computed((): (Date | null)[] => {
    // количество ячеек с датами - 5 недель
    const totalCells = 35

    const year = currentYear.value
    const month = currentMonth.value
    
    // даты текущего месяца
    const firstDay = new Date(year, month, 1)
    const lastDay = new Date(year, month + 1, 0)
    const totalCurrentMonthDays = lastDay.getDate()
    
    // Сколько дней надо взять от предыдущего месяца
    const daysFromPrevMonth = firstDay.getDay()
    const prevMonthLastDay = new Date(year, month, 0).getDate()
    
    // Сколько дней надо взять от следующего месяца
    const daysFromNextMonth = totalCells - (daysFromPrevMonth + totalCurrentMonthDays)
    

    const resultDates: (Date | null)[] = []

    // Кладём даты предыдущего месяца в обратном порядке, начиная с последнего
    for (let i = daysFromPrevMonth; i > 0; i--) {
        resultDates.push(new Date(year, month - 1, prevMonthLastDay - i))
    }
    
    // Даты текущего месяца
    for (let i = 0; i <= totalCurrentMonthDays; i++) {
        resultDates.push(new Date(year, month, i))
    }
    
    // Даты следующего месяца
    for (let i = 1; i <= daysFromNextMonth; i++) {
        resultDates.push(new Date(year, month + 1, i))
    }
    
    return resultDates
})

/** Ожидается формат гггг-мм-дд */
const parseDateProp = (dateString: string): void => {
    const [year, month, day] = dateString.split('-').map(Number)

    // отсчёт месяцев с "0"!
    const date = new Date(year, month - 1, day)
    
    if (!isNaN(date.getTime())) {
        selectedDate.value = new Date(date)
        currentYear.value = year
        currentMonth.value = month - 1
    } else {
        setToCurrentDate()
    }
}

const setToCurrentDate = (): void => {
    const date = new Date()

    selectedDate.value = date
    currentYear.value = date.getFullYear()
    currentMonth.value = date.getMonth()
}

const getMonthName = (monthIndex: number): string => {
    return currentDateNames.value.months[monthIndex]
}

const toPreviousMonth = (): void => {
    if (currentMonth.value === 0) {
        currentMonth.value = 11
        currentYear.value--
    } else {
        currentMonth.value--
    }
}

const toNextMonth = (): void => {
    if (currentMonth.value === 11) {
        currentMonth.value = 0
        currentYear.value++
    } else {
        currentMonth.value++
    }
}

const selectDate = (date: Date | null): void => {
    if (!date) return
  
    selectedDate.value = date
  
    const formattedDate = formatDate(date)
  
    emit('date-selected', formattedDate)
}

const isSelected = (date: Date | null): boolean => {
    if (!date || !selectedDate.value) return false

    return date.toDateString() === selectedDate.value.toDateString()
}

watch(() => props.date, (newDate: string | null | undefined) => {
    if (newDate) {
        parseDateProp(newDate)
    } else {
        setToCurrentDate()
    }
}, { immediate: true })

onMounted(() => {
    if (!props.date) {
        setToCurrentDate()
    }
})
</script>

<style scoped>
.calendar {
    width: 300px;
    padding: var(--gap);
    border: var(--border);
    display: grid;
    gap: var(--gap-sm);
}

.calendar__header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;

}

.calendar__header-dates {
    font-size: 1.2rem;
    display: flex;
    gap: calc(var(--gap) / 2);
}

.calendar__weekdays {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
}

.calendar__weekday {
    text-align: center;
    font-size: 0.8rem;
}

.calendar__grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: var(--gap-xs);
}

.calendar__grid-day {
    height: 2rem;
    aspect-ratio: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: background-color 0.2s;
}

.calendar__grid-day:hover {
    background-color: #cccccc50;
}

.calendar__grid-day.not-current-month {
    color: #999;
}

.calendar__grid-day.selected {
    outline: 1px solid cadetblue;
}

</style>