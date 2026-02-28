<template>
  <div class="dashboard">
    
    <table class="data-table">
      <thead>
        <tr>
          <th>Показатель</th>
          <th>Текущий день</th>
          <th>Вчера</th>
          <th>Этот день недели</th>
        </tr>
      </thead>
      <tbody>
        <template v-for="(row, index) in tableData" :key="index">
          <tr @click="toggleGraph(row)" 
              :class="{ 'selected-row': selectedRow === row }"
              class="main-row">
            <td>{{ row.indicator }}</td>
            <td className="data-table_current-day">{{ formatNumber(row.currentDay) }}</td>
            <td :class="getChangeClass(row.change)">{{ formatNumber(row.yesterday) }} <span>{{ formatPercent(row.change) }}</span></td>            
            <td :class="getColorForCell(row.indicator)">{{ formatNumber(row.thisDayOfTheWeek) }}</td>
          </tr>
          
          <tr v-if="selectedRow === row" class="graph-row">
            <td colspan="4" class="graph-cell">
              <div class="inline-chart-container">
                <canvas 
                  :id="getCanvasId(row)" 
                  ref="canvasElements"
                  style="width: 100%; height: 100%; display: block;">
                </canvas>
              </div>
            </td>
          </tr>
        </template>
      </tbody>
    </table>
  </div>
</template>

<script>
import { ref, nextTick, watch } from 'vue';
import Chart from 'chart.js/auto';

export default {
  name: 'AnalyticsDashboard',
  setup() {
    const tableData = ref([
      {
        indicator: 'Выручка, руб',
        currentDay: 500521,
        yesterday: 480521,
        change: 4,
        thisDayOfTheWeek: 4805121
      },
      {
        indicator: 'Наличные',
        currentDay: 300000,
        yesterday: 300000,
        change: 0,
        thisDayOfTheWeek: 300000
      },
      {
        indicator: 'Безналичный расчет',
        currentDay: 100000,
        yesterday: 100000,
        change: 0,
        thisDayOfTheWeek: 100000
      },
      {
        indicator: 'Кредитные карты',
        currentDay: 100521,
        yesterday: 100521,
        change: 0,
        thisDayOfTheWeek: 100521
      },
      {
        indicator: 'Средний чек, руб',
        currentDay: 1300,
        yesterday: 900,
        change: 44,
        thisDayOfTheWeek: 900
      },
      {
        indicator: 'Средний гость, руб',
        currentDay: 1200,
        yesterday: 800,
        change: 50,
        thisDayOfTheWeek: 800
      },
      {
        indicator: 'Удаления из чека (после оплаты), руб',
        currentDay: 1000,
        yesterday: 1100,
        change: -9,
        thisDayOfTheWeek: 900
      },
      {
        indicator: 'Удаления из чека (до оплаты), руб',
        currentDay: 1300,
        yesterday: 1300,
        change: 0,
        thisDayOfTheWeek: 900
      },
      {
        indicator: 'Количество чеков',
        currentDay: 34,
        yesterday: 36,
        change: -6,
        thisDayOfTheWeek: 34
      },
      {
        indicator: 'Количество гостей',
        currentDay: 34,
        yesterday: 36,
        change: -6,
        thisDayOfTheWeek: 32
      }
    ]);

    const selectedRow = ref(null);
    const chartInstances = ref(new Map());
    const canvasElements = ref([]);

    // Форматирование чисел
    const formatNumber = (value) => {
      if (value === undefined || value === null) return '—';
      return new Intl.NumberFormat('ru-RU').format(value);
    };

    const formatPercent = (value) => {
      if (value === undefined || value === null) return '—';
      const sign = value > 0 ? '+' : '';
      return `${sign}${value}%`;
    };

    const getChangeClass = (value) => {
      if (value > 0) return 'positive';
      if (value < 0) return 'negative';
      return 'zero'
    };

     // Прямое назначение цветов для ячеек
    const getColorForCell = (indicator) => {

      if (indicator === 'Выручка, руб') {
        return 'red-cell';
      }
      
      const greenIndicators = [
        'Средний чек, руб',
        'Средний гость, руб',
        'Удаления из чека (после оплаты), руб',
        'Удаления из чека (до оплаты), руб',
        'Количество гостей'
      ];
      
      if (greenIndicators.includes(indicator)) {
        return 'green-cell';
      }
      
      return '';
    };



    // Получение уникального ID для canvas
    const getCanvasId = (row) => {
      return `chart-${row.indicator.replace(/[^a-zA-Zа-яА-Я0-9]/g, '-')}`;
    };

    // Управление графиком
    const toggleGraph = async (row) => {
      if (selectedRow.value === row) {
        // Закрываем график
        await destroyChart(row);
        selectedRow.value = null;
      } else {
        // Закрываем предыдущий график если есть
        if (selectedRow.value) {
          await destroyChart(selectedRow.value);
        }
        // Открываем новый
        selectedRow.value = row;
        
        // Даем время на рендеринг canvas и создаем график
        setTimeout(() => {
          createChart(row);
        }, 50);
      }
    };

    // Уничтожение графика
    const destroyChart = async (row) => {
      if (!row) return;
      
      const chartId = getCanvasId(row);
      if (chartInstances.value.has(chartId)) {
        try {
          const chart = chartInstances.value.get(chartId);
          if (chart && typeof chart.destroy === 'function') {
            chart.destroy();
          }
        } catch (e) {
          console.warn('Error destroying chart:', e);
        } finally {
          chartInstances.value.delete(chartId);
        }
      }
      
      // Очищаем canvas если он существует
      await nextTick();
      const canvas = document.getElementById(chartId);
      if (canvas) {
        try {
          const ctx = canvas.getContext('2d');
          if (ctx) {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
          }
        } catch (e) {
          console.warn('Error clearing canvas:', e);
        }
      }
    };

    // Проверка валидности canvas
    const isCanvasValid = (canvas) => {
      return canvas && 
             canvas instanceof HTMLCanvasElement && 
             canvas.getContext && 
             typeof canvas.getContext === 'function';
    };

    // Создание линейного графика
    const createChart = (row) => {
      if (!row) return;

      // Получаем canvas по ID
      const canvasId = getCanvasId(row);
      const canvas = document.getElementById(canvasId);
      
      // Проверяем валидность canvas
      if (!isCanvasValid(canvas)) {
        console.warn(`Canvas with id ${canvasId} is not valid`);
        return;
      }

      try {
        // Уничтожаем старый график если есть
        if (chartInstances.value.has(canvasId)) {
          destroyChart(row);
        }

        // Даем время на очистку
        setTimeout(() => {
          try {
            // Проверяем canvas снова
            const freshCanvas = document.getElementById(canvasId);
            if (!isCanvasValid(freshCanvas)) {
              console.warn('Canvas became invalid during creation');
              return;
            }

            const ctx = freshCanvas.getContext('2d');
            if (!ctx) {
              console.warn('Could not get canvas context');
              return;
            }

            // Очищаем контекст
            ctx.clearRect(0, 0, freshCanvas.width, freshCanvas.height);
            
            // Подготовка данных для линейного графика
            const chartData = {
              labels: ['Текущий день', 'Вчера', 'Этот день недели'],
              datasets: [{
                label: row.indicator,
                data: [
                  row.currentDay,
                  row.yesterday,
                  row.thisDayOfTheWeek
                ],
                borderColor: 'rgb(0, 96, 0)',
                borderWidth: 2,
                pointBackgroundColor: 'rgb(0, 96, 0)',
                pointBorderColor: 'white',
                pointBorderWidth: 2,
                pointRadius: 6,
                pointHoverRadius: 8,
                tension: 0.3,
                fill: false
              }]
            };

            // Создаем новый график
            const newChart = new Chart(ctx, {
              type: 'line',
              data: chartData,
              options: {
                responsive: true,
                maintainAspectRatio: false,
                animation: false,
                plugins: {
                  legend: {
                    display: true,
                    position: 'top'
                  },
                  tooltip: {
                    callbacks: {
                      label: function(context) {
                        let label = context.dataset.label || '';
                        if (label) {
                          label += ': ';
                        }
                        if (context.parsed.y !== null) {
                          label += new Intl.NumberFormat('ru-RU').format(context.parsed.y);
                          
                          if (context.dataIndex === 0) {
                            label += ' (Производительность)';
                          } else if (context.dataIndex === 1) {
                            label += ' (Вчера)';
                          } else if (context.dataIndex === 2) {
                            label += ' (Этот день недели)';
                          }
                        }
                        return label;
                      }
                    }
                  }
                },
                scales: {
                  y: {
                    beginAtZero: true,
                    grid: {
                      color: 'rgba(0, 0, 0, 0.1)'
                    },
                    ticks: {
                      callback: function(value) {
                        return new Intl.NumberFormat('ru-RU').format(value);
                      }
                    }
                  },
                  x: {
                    grid: {
                      display: false
                    }
                  }
                }
              }
            });

            chartInstances.value.set(canvasId, newChart);
          } catch (e) {
            console.error('Error in chart creation timeout:', e);
          }
        }, 50);
      } catch (e) {
        console.error('Error creating chart:', e);
      }
    };

    // Следим за изменением выбранной строки
    watch(selectedRow, async (newVal, oldVal) => {
      if (oldVal && oldVal !== newVal) {
        await destroyChart(oldVal);
      }
    });

    return {
      tableData,
      selectedRow,
      canvasElements,
      formatNumber,
      formatPercent,
      getColorForCell,
      getChangeClass,
      getCanvasId,
      toggleGraph
    };
  }
};
</script>

<style scoped>
.dashboard {
  font-family: Roboto, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-weight: 600;
  color: #454545;
}

td:not(:first-child){
  text-align: end;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  background: white;
  border-radius: 8px;
  overflow: hidden;
}

.main-row td:nth-child(2), 
.data-table th:nth-child(2) { 
  background-color: rgb(212, 242, 255);
}

th, 
tr{
  background-color: #f4f4f4;
}
.data-table th {
  padding: 12px;
  text-align: center;
  border: 4px solid #fff;
  white-space: nowrap;
}

.data-table td {
  padding: 12px 23px;
}

.main-row td {
  border: 4px solid #fff;
  cursor: pointer;
  transition: background-color 0.2s;
  white-space: nowrap;
}

.main-row td:nth-child(3) {
  display: grid;
  grid-template-columns: 1fr 45px;
  gap: 10px;
}

.main-row:hover td {
  background-color: #f5f5f5;
}

.graph-row td {
  padding: 0;
  background-color: #fafafa;
  border-left: 4px solid #ddd;
  border-right: 4px solid #ddd;
}

.graph-cell {
  padding: 20px !important;
}

.inline-chart-container {
  position: relative;
  height: 300px;
  width: 100%;
  animation: slideDown 0.3s ease-out;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.positive, .green-cell {
  background-color: #e1fce2;
}

.positive span,
.zero span{
  color: #4caf50;
  font-weight: bold;
}

.negative, .red-cell {
  background-color: #ffd8d5;
}

.negative span{
  color: #f44336;
  font-weight: bold;
}


canvas {
  width: 100% !important;
  height: 100% !important;
  display: block;
}
</style>