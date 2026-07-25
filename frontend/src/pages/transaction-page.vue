<script setup lang="ts">
import { useTransactionStore } from '@/stores/use-transaction-store'
import type { CreateTransactionBody, Transaction, UpdateTransactionBody } from '@/models'

const transactionStore = useTransactionStore()
const { transactions, isLoading, error } = storeToRefs(transactionStore)

const headers = [
  { title: 'วันที่', key: 'date', width: '120px' },
  { title: 'ประเภท', key: 'type', width: '100px' },
  { title: 'หมวดหมู่', key: 'category', width: '150px' },
  { title: 'รายละเอียด', key: 'description' },
  { title: 'จำนวนเงิน', key: 'amount', align: 'end' as const },
  { title: 'Action', key: 'action', sortable: false, align: 'end' as const },
]

// Dialog state
const dialog = ref(false)
const deleteDialog = ref(false)
const isSubmitting = ref(false)
const editingTransaction = ref<Transaction | null>(null)
const deletingTransaction = ref<Transaction | null>(null)

const form = ref<CreateTransactionBody & UpdateTransactionBody>({
  type: 'expense',
  amount: 0,
  category: '',
  description: '',
  date: new Date().toISOString().split('T')[0],
})

function openCreate() {
  editingTransaction.value = null
  form.value = {
    type: 'expense',
    amount: 0,
    category: '',
    description: '',
    date: new Date().toISOString().split('T')[0],
  }
  dialog.value = true
}

function openEdit(transaction: Transaction) {
  editingTransaction.value = transaction
  form.value = {
    type: transaction.type,
    amount: transaction.amount,
    category: transaction.category,
    description: transaction.description,
    date: transaction.date,
  }
  dialog.value = true
}

function openDelete(transaction: Transaction) {
  deletingTransaction.value = transaction
  deleteDialog.value = true
}

async function submit() {
  isSubmitting.value = true
  try {
    if (editingTransaction.value)
      await transactionStore.updateTransaction(editingTransaction.value.id, form.value)
    else
      await transactionStore.createTransaction(form.value as CreateTransactionBody)
    dialog.value = false
  }
  finally {
    isSubmitting.value = false
  }
}

async function confirmDelete() {
  if (!deletingTransaction.value) return
  isSubmitting.value = true
  try {
    await transactionStore.deleteTransaction(deletingTransaction.value.id)
    deleteDialog.value = false
  }
  finally {
    isSubmitting.value = false
  }
}

// Computed summary
const totalIncome = computed(() =>
  transactions.value.filter(t => t.type === 'income').reduce((sum, t) => sum + t.amount, 0)
)

const totalExpense = computed(() =>
  transactions.value.filter(t => t.type === 'expense').reduce((sum, t) => sum + t.amount, 0)
)

const balance = computed(() => totalIncome.value - totalExpense.value)

function formatAmount(amount: number, type: string) {
  const color = type === 'income' ? 'success' : 'error'
  const sign = type === 'income' ? '+' : '-'
  return { color, text: `${sign}${amount.toLocaleString('th-TH')} ฿` }
}

function formatDate(date: string) {
  return new Date(date).toLocaleDateString('th-TH', { dateStyle: 'medium' })
}

onMounted(() => transactionStore.fetchTransactions())
</script>

<template>
  <div>
    <!-- Summary Cards -->
    <VRow class="mb-4">
      <VCol cols="12" md="4">
        <VCard color="success" variant="tonal">
          <VCardItem>
            <template #prepend>
              <VIcon icon="ri-arrow-up-circle-line" size="32" />
            </template>
            <VCardTitle>รายรับทั้งหมด</VCardTitle>
          </VCardItem>
          <VCardText>
            <span class="text-h4 font-weight-bold">+{{ totalIncome.toLocaleString('th-TH') }} ฿</span>
          </VCardText>
        </VCard>
      </VCol>

      <VCol cols="12" md="4">
        <VCard color="error" variant="tonal">
          <VCardItem>
            <template #prepend>
              <VIcon icon="ri-arrow-down-circle-line" size="32" />
            </template>
            <VCardTitle>รายจ่ายทั้งหมด</VCardTitle>
          </VCardItem>
          <VCardText>
            <span class="text-h4 font-weight-bold">-{{ totalExpense.toLocaleString('th-TH') }} ฿</span>
          </VCardText>
        </VCard>
      </VCol>

      <VCol cols="12" md="4">
        <VCard :color="balance >= 0 ? 'primary' : 'warning'" variant="tonal">
          <VCardItem>
            <template #prepend>
              <VIcon :icon="balance >= 0 ? 'ri-wallet-3-line' : 'ri-alert-line'" size="32" />
            </template>
            <VCardTitle>ยอดคงเหลือ</VCardTitle>
          </VCardItem>
          <VCardText>
            <span class="text-h4 font-weight-bold">{{ balance.toLocaleString('th-TH') }} ฿</span>
          </VCardText>
        </VCard>
      </VCol>
    </VRow>

    <!-- Data Table -->
    <VCard>
      <VCardTitle class="d-flex align-center justify-space-between pa-4">
        <span class="text-h6">รายการรายรับรายจ่าย</span>
        <VBtn
          color="primary"
          prepend-icon="ri-add-circle-line"
          @click="openCreate"
        >
          เพิ่มรายการ
        </VBtn>
      </VCardTitle>

      <VDivider />

      <VAlert
        v-if="error"
        type="error"
        class="ma-4"
        :text="error"
        closable
      />

      <VDataTable
        :headers="headers"
        :items="transactions"
        :loading="isLoading"
        hover
      >
        <template #item.date="{ item }">
          {{ formatDate(item.date) }}
        </template>

        <template #item.type="{ item }">
          <VChip
            :color="item.type === 'income' ? 'success' : 'error'"
            size="small"
          >
            {{ item.type === 'income' ? 'รายรับ' : 'รายจ่าย' }}
          </VChip>
        </template>

        <template #item.amount="{ item }">
          <span :class="`text-${item.type === 'income' ? 'success' : 'error'}`">
            {{ formatAmount(item.amount, item.type).text }}
          </span>
        </template>

        <template #item.action="{ item }">
          <div class="d-flex gap-2 justify-end">
            <VBtn
              icon="ri-edit-line"
              variant="text"
              size="small"
              color="primary"
              @click="openEdit(item)"
            />
            <VBtn
              icon="ri-delete-bin-line"
              variant="text"
              size="small"
              color="error"
              @click="openDelete(item)"
            />
          </div>
        </template>
      </VDataTable>
    </VCard>

    <!-- Create / Edit Dialog -->
    <VDialog v-model="dialog" max-width="600" persistent>
      <VCard>
        <VCardTitle>
          {{ editingTransaction ? 'แก้ไขรายการ' : 'เพิ่มรายการใหม่' }}
        </VCardTitle>
        <VCardText>
          <VForm @submit.prevent="submit">
            <VRow>
              <VCol cols="12" md="6">
                <VSelect
                  v-model="form.type"
                  label="ประเภท"
                  :items="[
                    { title: 'รายรับ', value: 'income' },
                    { title: 'รายจ่าย', value: 'expense' },
                  ]"
                  item-title="title"
                  item-value="value"
                  variant="outlined"
                  required
                />
              </VCol>

              <VCol cols="12" md="6">
                <VTextField
                  v-model.number="form.amount"
                  label="จำนวนเงิน"
                  type="number"
                  prefix="฿"
                  variant="outlined"
                  required
                />
              </VCol>

              <VCol cols="12" md="6">
                <VTextField
                  v-model="form.category"
                  label="หมวดหมู่"
                  placeholder="เช่น อาหาร, ค่าเดินทาง, เงินเดือน"
                  variant="outlined"
                  required
                />
              </VCol>

              <VCol cols="12" md="6">
                <VTextField
                  v-model="form.date"
                  label="วันที่"
                  type="date"
                  variant="outlined"
                  required
                />
              </VCol>

              <VCol cols="12">
                <VTextarea
                  v-model="form.description"
                  label="รายละเอียด"
                  placeholder="รายละเอียดเพิ่มเติม (ไม่บังคับ)"
                  variant="outlined"
                  rows="3"
                />
              </VCol>
            </VRow>
          </VForm>
        </VCardText>
        <VCardActions>
          <VSpacer />
          <VBtn
            variant="text"
            @click="dialog = false"
          >
            ยกเลิก
          </VBtn>
          <VBtn
            color="primary"
            :loading="isSubmitting"
            @click="submit"
          >
            {{ editingTransaction ? 'บันทึก' : 'เพิ่มรายการ' }}
          </VBtn>
        </VCardActions>
      </VCard>
    </VDialog>

    <!-- Delete Dialog -->
    <VDialog v-model="deleteDialog" max-width="400">
      <VCard>
        <VCardTitle class="text-error">
          <VIcon icon="ri-delete-bin-line" class="me-2" />
          ยืนยันการลบ
        </VCardTitle>
        <VCardText>
          คุณต้องการลบรายการ "{{ deletingTransaction?.description || deletingTransaction?.category }}" จำนวน {{ deletingTransaction?.amount.toLocaleString('th-TH') }} ฿ ใช่หรือไม่?
        </VCardText>
        <VCardActions>
          <VSpacer />
          <VBtn variant="text" @click="deleteDialog = false">
            ยกเลิก
          </VBtn>
          <VBtn
            color="error"
            :loading="isSubmitting"
            @click="confirmDelete"
          >
            ลบ
          </VBtn>
        </VCardActions>
      </VCard>
    </VDialog>
  </div>
</template>
