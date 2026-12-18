<template>
  <div class="grid grid-cols-12 gap-4">
    <div class="col-span-12 md:col-span-4">
      <StatIndicator label="Total Expenses" :details="totalExpenses()" is-currency />
    </div>
    <div class="relative col-span-12 md:col-span-4">
      <Select
        v-model="selectedType"
        class="!absolute top-5 right-6 w-32"
        size="small"
        :options="typeOptions"
        option-value="value"
        option-label="label"
      />
      <StatIndicator label="Total Expenses For Type" :details="expensesForType" is-currency />
    </div>
    <div class="col-span-12 md:col-span-4">
      <StatIndicator label="Average COGS" :details="averageCogs()" is-currency />
    </div>

    <div class="dark:border-surface-700 dark:bg-surface-900 col-span-12 w-full rounded-md border border-gray-200 bg-white p-8 shadow">
      <div class="mb-2 flex items-center justify-between">
        <div class="flex gap-4 md:flex-row md:items-center">
          <span class="text-lg">Expenses</span>
        </div>
        <div class="flex items-center gap-2">
          <Button label="Profit" icon="pi pi-refresh" :loading="isRefreshProfitLoading" severity="secondary" @click="handleRefreshProfitClick" />
          <Button icon="pi pi-plus" @click="openExpenseModal()" />
          <Button icon="pi pi-file-arrow-up" severity="info" @click="openExpenseUploadModal()" />
        </div>
      </div>
      <ag-grid-vue ref="grid" class="h-[calc(100vh-270px)] [&_.ag-row]:!cursor-pointer" :grid-options :column-defs :row-data="expenses" />
    </div>
  </div>

  <Dialog v-model:visible="isModalVisible" modal header="Expense">
    <Form v-slot="$form" ref="form" class="flex flex-col gap-4" :initial-values :resolver @submit="handleSubmit">
      <div class="flex items-center gap-2">
        <div class="flex flex-col gap-1">
          <label for="type" class="ml-3 text-sm">Type</label>
          <Select name="type" class="min-w-36" :options="typeOptions" option-value="value" option-label="label" />
          <Message v-if="$form.type?.invalid" severity="error" size="small" variant="simple">{{ $form.type.error?.message }}</Message>
        </div>
        <div class="flex w-full flex-col gap-1">
          <label for="name" class="ml-3 text-sm">Name</label>
          <InputText name="name" />
          <Message v-if="$form.name?.invalid" severity="error" size="small" variant="simple">{{ $form.name.error?.message }}</Message>
        </div>
      </div>

      <div class="flex w-full items-center gap-2">
        <div class="flex w-full flex-col gap-1">
          <label for="price" class="ml-3 text-sm">Price</label>
          <IconField>
            <InputIcon class="pi pi-dollar" />
            <InputNumber name="price" fluid currency="USD" mode="currency" />
          </IconField>
          <Message v-if="$form.price?.invalid" severity="error" size="small" variant="simple">{{ $form.price.error?.message }}</Message>
        </div>

        <div class="flex w-full flex-col gap-1">
          <label for="quantity" class="ml-3 text-sm">Quantity</label>
          <InputNumber name="quantity" />
          <Message v-if="$form.quantity?.invalid" severity="error" size="small" variant="simple">{{ $form.quantity.error?.message }}</Message>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <div class="flex flex-col gap-1">
          <label for="purchaseDate" class="ml-3 text-sm">Purchase Date</label>
          <IconField>
            <InputIcon class="pi pi-calendar" />
            <DatePicker name="purchaseDate" />
          </IconField>
          <Message v-if="$form.purchaseDate?.invalid" severity="error" size="small" variant="simple">{{ $form.purchaseDate.error?.message }}</Message>
        </div>

        <div class="flex flex-col gap-1">
          <label for="url" class="ml-3 text-sm">URL</label>
          <IconField>
            <InputIcon class="pi pi-link" />
            <InputText name="url" fluid />
          </IconField>
          <Message v-if="$form.url?.invalid" severity="error" size="small" variant="simple">{{ $form.url.error?.message }}</Message>
        </div>
      </div>

      <InputText name="id" class="hidden" />
      <Button class="mt-2" type="submit" label="Submit" :loading="isSubmitLoading" />
    </Form>
  </Dialog>
  <Dialog v-model:visible="isUploadModalOpen" modal header="Upload Expenses">
    <div class="flex flex-col items-end gap-4">
      <Message severity="secondary" class="mt-1">
        Download the <a :href="uploadTemplate" download="expenses_upload_template.csv" class="text-blue-400">template</a> and fill it with the
        expenses you would like to upload. The valid expense types are cards, supplies, and other.
      </Message>
      <div class="w-full">
        <div class="mb-1">Expenses Csv</div>
        <FileUpload accept=".csv" mode="basic" @select="handleExpensesUpload" />
      </div>
      <Button label="Submit" class="align-end" :disabled="!uploadExpenses" :loading="isUploadLoading" @click="submitExpensesUpload" />
    </div>
  </Dialog>
</template>

<script setup lang="ts">
import uploadTemplate from '@/assets/expenses_upload_template.csv?url';
import StatIndicator from '@/components/StatIndicator.vue';
import { OrderService } from '@/service/order-service';
import { useOrderStore } from '@/store/order-store';
import { Collections, ExpensesTypeOptions, type ExpensesRecord } from '@/types/pocketbase-types';
import { formatCurrency } from '@/util/functions';
import pb from '@/util/pocketbase';
import { Form, type FormInstance, type FormSubmitEvent } from '@primevue/forms';
import {
  Button,
  Dialog,
  IconField,
  InputIcon,
  Select,
  InputNumber,
  InputText,
  Message,
  useToast,
  DatePicker,
  FileUpload,
  type FileUploadSelectEvent
} from 'primevue';
import { onMounted, reactive, ref, nextTick, useTemplateRef, computed } from 'vue';
import type { GridOptions, ColDef, ValueFormatterParams, ICellRendererParams } from 'ag-grid-community';
import { AgGridVue } from 'ag-grid-vue3';
import { useAgGridTheme } from '@/composables/useAgGridTheme';
import { parseExpensesCsv, type ExpensesCsv } from '@/util/csv-parse';
// Types ------------------------------------------------------------------------------
interface FormValues {
  type?: string;
  quantity?: number;
  name?: string;
  price?: number;
  url?: string;
  purchaseDate?: Date;
  id?: string;
}

// Component Info (props/emits) -------------------------------------------------------

// Template Refs ----------------------------------------------------------------------
const grid = ref();
const form = useTemplateRef<FormInstance>('form');

// Variables --------------------------------------------------------------------------
const toast = useToast();
const theme = useAgGridTheme();

const gridOptions: GridOptions<ExpensesRecord> = {
  theme: theme.value,
  defaultColDef: { filter: true },
  pagination: true,
  paginationPageSize: 20,
  suppressCellFocus: true,
  onRowClicked: (e) => {
    openExpenseModal(e.data?.id);
  },
  onModelUpdated: (e) => {
    e.api.autoSizeAllColumns();
    nextTick(() => {
      if (e.api.getAllDisplayedColumnGroups()!.reduce((acc, c) => acc + c.getActualWidth(), 0) < grid.value?.$el.clientWidth) {
        e.api.sizeColumnsToFit();
      }
    });
  }
};

const columnDefs: ColDef<ExpensesRecord>[] = [
  {
    field: 'type',
    cellRenderer: (params: ICellRendererParams) =>
      `<span class="${getTypeClass(params.data.type)} rounded-sm px-2 py-0.5 text-xs font-bold">${params.data.type}</span>`
  },
  { field: 'name' },
  { field: 'price', valueFormatter: (params: ValueFormatterParams) => formatCurrency(params.data.price) ?? '-' },
  { field: 'quantity' },
  {
    field: 'purchaseDate',
    valueFormatter: (params: ValueFormatterParams) => (params.data.purchaseDate ? new Date(params.data.purchaseDate).toLocaleDateString() : '-'),
    comparator: (a, b) => {
      const timeA = a ? new Date(a).getTime() : Infinity;
      const timeB = b ? new Date(b).getTime() : Infinity;
      return timeA - timeB;
    },
    filter: 'agDateColumnFilter',
    filterParams: {
      comparator: (filterLocalDateAtMidnight: Date, cellValue: unknown) => {
        if (!cellValue) return -1;
        const cellDate = cellValue instanceof Date ? cellValue : new Date(cellValue as string);
        if (Number.isNaN(cellDate.getTime())) return -1;
        const cellMidnight = new Date(cellDate.getFullYear(), cellDate.getMonth(), cellDate.getDate());
        if (cellMidnight < filterLocalDateAtMidnight) return -1;
        if (cellMidnight > filterLocalDateAtMidnight) return 1;
        return 0;
      }
    }
  },
  {
    field: 'url',
    headerName: 'URL',
    cellRenderer: (params: ICellRendererParams) => `<a class="text-blue-500" href="${params.data.url}" target="_blank">${params.data.url}</a>`
  }
];
// Reactive Variables -----------------------------------------------------------------
const expenses = ref<ExpensesRecord[]>([]);

const isModalVisible = ref(false);
const isSubmitLoading = ref(false);
const isRefreshProfitLoading = ref(false);

const isUploadModalOpen = ref(false);
const isUploadLoading = ref(false);

const initialValues = reactive({
  type: null,
  quantity: null,
  name: '',
  price: '',
  url: '',
  purchaseDate: '',
  id: ''
});

const typeOptions = [
  { label: 'Cards', value: 'cards' },
  { label: 'Supplies', value: 'supplies' },
  { label: 'Other', value: 'other' },
  { label: 'Sealed', value: 'sealed' }
];

const uploadExpenses = ref<ExpensesCsv[]>();

const selectedType = ref<ExpensesTypeOptions>(ExpensesTypeOptions.cards);
const expensesForType = computed(() =>
  expenses.value.reduce((sum, order) => (order.type === selectedType.value ? sum + (order.price ?? 0) : sum), 0)
);

// Provided ---------------------------------------------------------------------------

// Exposed ----------------------------------------------------------------------------

// Injections -------------------------------------------------------------------------

// Watchers ---------------------------------------------------------------------------

// Methods ----------------------------------------------------------------------------
const resolver = ({ values }: { values: FormValues }) => {
  const errors: Record<string, { message: string }[]> = {};

  if (!values.type) {
    errors.type = [{ message: 'Type is required' }];
  }

  if (values.type === 'cards' && !values.quantity) {
    errors.quantity = [{ message: 'Quantity is required for card expenses' }];
  }

  if (!values.name) {
    errors.name = [{ message: 'Name is required' }];
  }

  if (!values.price) {
    errors.price = [{ message: 'Price is required' }];
  }

  if (values.type === 'cards' && !values.purchaseDate) {
    errors.purchaseDate = [{ message: 'Purchase date is required for card expenses' }];
  }

  return {
    values, // (Optional) Used to pass current form values to submit event.
    errors
  };
};

const handleSubmit = async (event: FormSubmitEvent) => {
  if (event.valid) {
    isSubmitLoading.value = true;

    if (event.values.id) {
      await pb.collection(Collections.Expenses).update(event.values.id, event.values);
    } else {
      await pb.collection(Collections.Expenses).create(event.values);
    }

    event.reset();
    expenses.value = await pb.collection(Collections.Expenses).getFullList();
    isSubmitLoading.value = false;
    isModalVisible.value = false;
  }
};

const totalExpenses = () => {
  return expenses.value.reduce((sum, order) => sum + (order.price ?? 0), 0);
};

const averageCogs = () => {
  const cardExpenses = expenses.value.filter((e) => e.type === ExpensesTypeOptions.cards);
  const totalSpentOnCards = cardExpenses.reduce((sum, expense) => sum + (expense.price ?? 0), 0);
  const quantityCardsPurchased = cardExpenses.reduce((sum, expense) => sum + (expense.quantity ?? 0), 0);
  return totalSpentOnCards / quantityCardsPurchased;
};

const getTypeClass = (type: ExpensesTypeOptions): string => {
  switch (type) {
    case ExpensesTypeOptions.cards:
      return 'bg-green-200 text-green-600';
    case ExpensesTypeOptions.supplies:
      return 'bg-blue-200 text-blue-600';
    case ExpensesTypeOptions.other:
      return 'bg-gray-200 text-gray-600';
    case ExpensesTypeOptions.sealed:
      return 'bg-yellow-200 text-yellow-600';
  }
};

const handleRefreshProfitClick = async () => {
  isRefreshProfitLoading.value = true;

  const cardExpenses = expenses.value.filter((e) => e.type === ExpensesTypeOptions.cards && e.purchaseDate);

  cardExpenses.sort((a, b) => new Date(a.purchaseDate ?? '').getTime() - new Date(b.purchaseDate ?? '').getTime());

  let totalSpent = 0;
  let totalQuantity = 0;

  const historicalCogs: { date: string; averageCogs: number }[] = [];

  for (const expense of cardExpenses) {
    const quantity = expense.quantity ?? 0;
    const price = expense.price ?? 0;

    totalSpent += price;
    totalQuantity += quantity;

    if (totalQuantity === 0) continue;

    const averageCogs = totalSpent / totalQuantity;

    historicalCogs.push({
      date: expense.purchaseDate!,
      averageCogs
    });
  }

  const orderService = new OrderService();
  await orderService.refreshProfit(historicalCogs);

  const orderStore = useOrderStore();
  await orderStore.refresh();
  toast.add({ summary: 'Profit Refresh', detail: 'Profit calculations were refreshed for all orders.', severity: 'success', life: 3000 });

  isRefreshProfitLoading.value = false;
};

const openExpenseModal = async (expenseId?: string) => {
  isModalVisible.value = true;
  await nextTick();
  form.value?.reset();

  if (expenseId) {
    const res = await pb.collection(Collections.Expenses).getOne(expenseId);
    form.value?.setValues({
      type: res.type,
      quantity: res.quantity,
      name: res.name,
      price: res.price,
      url: res.url,
      purchaseDate: new Date(res.purchaseDate),
      id: res.id
    });
  }
};

const openExpenseUploadModal = () => {
  isUploadModalOpen.value = true;
};

const handleExpensesUpload = async (event: FileUploadSelectEvent) => {
  try {
    uploadExpenses.value = await parseExpensesCsv(event.files[0]);
  } catch {
    toast.add({
      severity: 'error',
      summary: 'Csv Upload Error',
      detail: 'There was a problem uploading the selected csv. Please make sure you filled out the template correctly.',
      life: 3000
    });
  }
};

const submitExpensesUpload = async () => {
  try {
    isUploadLoading.value = true;
    const batch = pb.createBatch();
    uploadExpenses.value?.forEach((e) =>
      batch.collection(Collections.Expenses).create({ ...e, purchaseDate: e.purchaseDate ? new Date(e.purchaseDate).toISOString() : '' })
    );
    await batch.send();
    isUploadModalOpen.value = false;
    toast.add({
      severity: 'success',
      summary: 'Csv Uploaded',
      detail: 'The uploaded expenses were successfully saved.',
      life: 3000
    });
    expenses.value = await pb.collection(Collections.Expenses).getFullList();
  } catch {
    toast.add({
      severity: 'error',
      summary: 'Upload Submit Error',
      detail: 'There was a problem saving the expenses.',
      life: 3000
    });
  } finally {
    isUploadLoading.value = false;
  }
};

// Lifecycle Hooks --------------------------------------------------------------------
onMounted(async () => {
  expenses.value = await pb.collection(Collections.Expenses).getFullList();
});
</script>
