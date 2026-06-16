<template>
  <div class="restock">
    <div class="page-header">
      <h2>Restock Planner</h2>
      <p>Allocate a budget across items that need restocking.</p>
    </div>

    <!-- Budget Input Panel -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Budget</h3>
      </div>
      <div class="flex items-center gap-3 pt-1">
        <div class="flex items-center border border-slate-300 rounded-lg overflow-hidden focus-within:border-blue-500 focus-within:ring-2 focus-within:ring-blue-100 bg-slate-50 transition-all">
          <span class="px-3 py-2 text-slate-500 font-medium bg-slate-100 border-r border-slate-300 select-none">$</span>
          <input
            v-model.number="budget"
            type="number"
            min="0"
            placeholder="e.g. 10000"
            class="px-3 py-2 bg-transparent outline-none text-slate-800 w-48 text-sm"
            @keyup.enter="calculate"
          />
        </div>
        <button
          @click="calculate"
          :disabled="loading || !budget || budget <= 0"
          class="px-4 py-2 bg-blue-600 text-white text-sm font-semibold rounded-lg hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
        >
          {{ loading ? 'Calculating...' : 'Get Recommendations' }}
        </button>
        <span class="text-xs text-slate-400">Respects active warehouse / category filters.</span>
      </div>
    </div>

    <!-- Error State -->
    <div v-if="error" class="error">{{ error }}</div>

    <!-- Results Section -->
    <template v-if="result">
      <!-- Summary Bar -->
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">Items Recommended</div>
          <div class="stat-value">{{ result.items_count }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Total Cost</div>
          <div class="stat-value">{{ formatCurrency(result.total_cost) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Remaining Budget</div>
          <div class="stat-value">{{ formatCurrency(result.remaining_budget) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Budget Used</div>
          <div class="stat-value">{{ budgetUsedPct }}%</div>
        </div>
      </div>

      <!-- Recommendations Table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">
            Recommendations
            <span class="text-sm font-normal text-slate-400 ml-2">
              {{ result.fully_funded }} fully funded
              <template v-if="result.partially_funded > 0">, {{ result.partially_funded }} partial</template>
            </span>
          </h3>
        </div>

        <!-- Empty State -->
        <div
          v-if="result.recommendations.length === 0"
          class="py-12 text-center text-slate-400 text-sm"
        >
          No items need restocking within this budget.
        </div>

        <!-- Table -->
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>Priority</th>
                <th>Item</th>
                <th>Category</th>
                <th>Warehouse</th>
                <th>On Hand</th>
                <th>Reorder Pt</th>
                <th>Shortfall</th>
                <th>To Order</th>
                <th>Unit Cost</th>
                <th>Line Total</th>
                <th>Demand</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in result.recommendations"
                :key="item.sku"
                :class="{ 'opacity-60': item.is_partial }"
              >
                <td>
                  <span :class="['badge', priorityBadgeClass(item.priority)]">
                    {{ item.priority }}
                  </span>
                </td>
                <td>
                  <div class="font-semibold text-slate-800">{{ item.name }}</div>
                  <div class="text-xs text-slate-400 mt-0.5">{{ item.sku }}</div>
                </td>
                <td>{{ item.category }}</td>
                <td>{{ item.warehouse }}</td>
                <td>{{ formatNumber(item.quantity_on_hand) }}</td>
                <td>{{ formatNumber(item.reorder_point) }}</td>
                <td class="text-red-600 font-medium">{{ formatNumber(item.shortfall) }}</td>
                <td>
                  {{ formatNumber(item.recommended_qty) }}
                  <span v-if="item.is_partial" class="text-xs text-slate-400 italic ml-1">(partial)</span>
                </td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td class="font-medium">{{ formatCurrency(item.line_total) }}</td>
                <td>
                  <span :class="demandTrendClass(item.demand_trend)">
                    {{ demandTrendLabel(item.demand_trend) }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </template>
  </div>
</template>

<script>
import { ref, computed } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'

export default {
  name: 'Restock',
  setup() {
    const { getCurrentFilters } = useFilters()
    const budget = ref('')
    const loading = ref(false)
    const error = ref(null)
    const result = ref(null)

    const calculate = async () => {
      if (!budget.value || budget.value <= 0) return
      try {
        loading.value = true
        error.value = null
        const filters = getCurrentFilters()
        result.value = await api.getRestockRecommendations(Number(budget.value), filters)
      } catch (err) {
        error.value = 'Failed to get recommendations: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const formatCurrency = (value) =>
      value.toLocaleString('en-US', { style: 'currency', currency: 'USD' })

    const formatNumber = (value) => value.toLocaleString()

    const budgetUsedPct = computed(() =>
      result.value ? ((result.value.total_cost / result.value.budget) * 100).toFixed(1) : '0'
    )

    const priorityBadgeClass = (priority) => {
      switch (priority) {
        case 'critical': return 'danger'
        case 'high': return 'warning'
        case 'medium': return 'info'
        default: return ''
      }
    }

    const demandTrendLabel = (trend) => {
      switch (trend) {
        case 'increasing': return '▲ Increasing'
        case 'stable': return '— Stable'
        case 'decreasing': return '▼ Decreasing'
        default: return '—'
      }
    }

    const demandTrendClass = (trend) => {
      switch (trend) {
        case 'increasing': return 'text-green-600 font-medium text-sm'
        case 'decreasing': return 'text-red-500 font-medium text-sm'
        default: return 'text-slate-400 text-sm'
      }
    }

    return {
      budget,
      loading,
      error,
      result,
      calculate,
      formatCurrency,
      formatNumber,
      budgetUsedPct,
      priorityBadgeClass,
      demandTrendLabel,
      demandTrendClass
    }
  }
}
</script>
