<script setup>
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router';
import { useI18n } from 'vue-i18n';

const router = useRouter();
const { locale } = useI18n();

// Estados
const operatorData = ref([
  {
    id: 1,
    operatorName: 'Elena Vargas',
    establishment: null,
    isSelected: false
  },
  {
    id: 2,
    operatorName: 'Roberto Castillo',
    establishment: null,
    isSelected: false
  },
  {
    id: 3,
    operatorName: 'Sandra Quispe',
    establishment: null,
    isSelected: false
  },
  {
    id: 4,
    operatorName: 'Miguel Ramos',
    establishment: 'Hospital Regional Valle Verde',
    isSelected: true
  },
  {
    id: 5,
    operatorName: 'Patricia Condori',
    establishment: 'Clínica HealthCare Perú',
    isSelected: true
  },
  {
    id: 6,
    operatorName: 'Julio Mamani',
    establishment: 'Clínica Vida Plena',
    isSelected: true
  },
  {
    id: 7,
    operatorName: 'Carmen Huanca',
    establishment: 'Clínica MediSalud',
    isSelected: true
  }
]);

const establishments = ref([
  'Hospital Nacional San Martín',
  'Hospital Regional Santa Rosa',
  'Hospital General Los Olivos',
  'Hospital Regional Valle Verde',
  'Clínica MediSalud',
  'Clínica HealthCare Perú',
  'Clínica Vida Plena'
]);

// Métodos
const selectOperator = (operator) => {
  operator.isSelected = true;
};

const selectEstablishment = (operator, establishment) => {
  operator.establishment = establishment;
  operator.isSelected = true;
};

const confirm = () => {
  console.log('Confirmar asignaciones:', operatorData.value);
  // TODO: Enviar datos al servicio
  alert('Asignaciones confirmadas');
};

const goBack = () => {
  router.back();
};

const changeLanguage = (lang) => {
  locale.value = lang;
};
</script>

<template>
  <div class="container">
    <!-- Título principal -->
    <h1 class="page-title">{{ $t('establishment.assignOperator') || 'ASSIGN OPERATOR' }}</h1>

    <!-- Tabla de asignación -->
    <div class="table-wrapper">
      <table class="assignment-table">
        <thead>
        <tr>
          <th class="col-operators">{{ $t('common.operators') || 'OPERATORS' }}</th>
          <th class="col-select"></th>
          <th class="col-establishments">{{ $t('common.establishments') || 'ESTABLISHMENTS' }}</th>
          <th class="col-radio"></th>
        </tr>
        </thead>
        <tbody>
        <tr v-for="operator in operatorData" :key="operator.id" :class="{ selected: operator.isSelected }">
          <!-- Operador -->
          <td class="operator-name">
            {{ operator.operatorName }}
          </td>

          <!-- Botón SELECT -->
          <td class="select-btn-cell">
            <button
                @click="selectOperator(operator)"
                :class="['btn-select', { disabled: operator.isSelected }]"
                :disabled="operator.isSelected"
            >
              {{ operator.isSelected ? $t('common.selected') || 'SELECTED' : $t('common.select') || 'SELECT' }}
            </button>
          </td>

          <!-- Establecimiento -->
          <td class="establishment-name">
            {{ operator.establishment || '-' }}
          </td>

          <!-- Radio button / Checkbox -->
          <td class="radio-cell">
            <div
                @click="selectEstablishment(operator, operator.establishment)"
                :class="['radio-button', { active: operator.isSelected && operator.establishment }]"
            ></div>
          </td>
        </tr>
        </tbody>
      </table>
    </div>

    <!-- Botones de acción -->
    <div class="actions-container">
      <button @click="confirm" class="btn-confirm">
        {{ $t('common.confirm') || 'CONFIRM' }}
      </button>
      <button @click="goBack" class="btn-return">
        {{ $t('common.return') || 'RETURN' }}
      </button>
    </div>

    <!-- Selector de idioma -->
    <div class="language-selector">
      <button
          @click="changeLanguage('en')"
          :class="{ active: locale === 'en' }"
          class="lang-btn"
      >
        EN
      </button>
      <span class="lang-separator">|</span>
      <button
          @click="changeLanguage('es')"
          :class="{ active: locale === 'es' }"
          class="lang-btn"
      >
        ES
      </button>
    </div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  padding: 2rem;
  background-color: #f5f5f5;
  min-height: 100vh;
}

/* Título */
.page-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #ff9500;
  text-align: center;
  margin: 1rem 0;
  letter-spacing: 0.5px;
}

/* Tabla */
.table-wrapper {
  width: 100%;
  max-width: 900px;
  background-color: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.assignment-table {
  width: 100%;
  border-collapse: collapse;
  background-color: white;
}

.assignment-table thead {
  background-color: #f9f9f9;
  border-bottom: 2px solid #ddd;
}

.assignment-table th {
  padding: 1rem;
  text-align: center;
  font-size: 0.95rem;
  font-weight: 700;
  color: #2c3e50;
  letter-spacing: 0.5px;
}

.col-operators {
  width: 25%;
}

.col-select {
  width: 15%;
}

.col-establishments {
  width: 50%;
}

.col-radio {
  width: 10%;
}

.assignment-table tbody tr {
  border-bottom: 1px solid #efefef;
  transition: background-color 0.3s ease;
}

.assignment-table tbody tr:hover {
  background-color: #fafafa;
}

.assignment-table tbody tr.selected {
  background-color: #fef5f0;
}

.assignment-table td {
  padding: 1rem;
  text-align: center;
  color: #555;
}

.operator-name,
.establishment-name {
  font-weight: 500;
  color: #ff9500;
}

/* Botón SELECT */
.select-btn-cell {
  display: flex;
  justify-content: center;
  align-items: center;
}

.btn-select {
  padding: 0.5rem 1rem;
  font-size: 0.85rem;
  font-weight: 600;
  color: #2c3e50;
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s ease;
  letter-spacing: 0.3px;
}

.btn-select:hover:not(.disabled) {
  border-color: #ff9500;
  color: #ff9500;
  background-color: #fff9f3;
}

.btn-select.disabled {
  background-color: #ff9500;
  color: white;
  border-color: #ff9500;
  cursor: not-allowed;
}

.btn-select:active:not(.disabled) {
  transform: scale(0.98);
}

/* Radio button circular */
.radio-cell {
  display: flex;
  justify-content: center;
  align-items: center;
}

.radio-button {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: 2px solid #ddd;
  background-color: white;
  cursor: pointer;
  transition: all 0.3s ease;
}

.radio-button:hover {
  border-color: #ff9500;
}

.radio-button.active {
  background-color: #ff9500;
  border-color: #ff9500;
}

/* Contenedor de acciones */
.actions-container {
  display: flex;
  gap: 1.5rem;
  margin-top: 1rem;
}

/* Botón CONFIRM */
.btn-confirm {
  padding: 0.75rem 2.5rem;
  font-size: 0.95rem;
  font-weight: 700;
  color: white;
  background-color: #ff9500;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
  letter-spacing: 0.5px;
}

.btn-confirm:hover {
  background-color: #e68500;
  box-shadow: 0 4px 12px rgba(255, 149, 0, 0.3);
}

.btn-confirm:active {
  transform: scale(0.98);
}

/* Botón RETURN */
.btn-return {
  padding: 0.75rem 2.5rem;
  font-size: 0.95rem;
  font-weight: 700;
  color: white;
  background-color: #1e3a5f;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
  letter-spacing: 0.5px;
}

.btn-return:hover {
  background-color: #162d47;
  box-shadow: 0 4px 12px rgba(30, 58, 95, 0.3);
}

.btn-return:active {
  transform: scale(0.98);
}

/* Selector de idioma */
.language-selector {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 1rem;
  font-size: 1.2rem;
  font-weight: 700;
  color: #ff9500;
}

.lang-btn {
  background-color: transparent;
  border: none;
  cursor: pointer;
  font-size: 1.2rem;
  font-weight: 700;
  color: #999;
  padding: 0.25rem 0.5rem;
  transition: all 0.3s ease;
}

.lang-btn.active {
  color: #ff9500;
}

.lang-btn:hover {
  color: #ff9500;
}

.lang-separator {
  color: #ff9500;
  margin: 0 0.25rem;
}

/* Responsive */
@media (max-width: 768px) {
  .container {
    padding: 1rem;
    gap: 1.5rem;
  }

  .page-title {
    font-size: 1.8rem;
  }

  .assignment-table {
    font-size: 0.9rem;
  }

  .assignment-table th,
  .assignment-table td {
    padding: 0.75rem 0.5rem;
  }

  .col-operators {
    width: 20%;
  }

  .col-select {
    width: 18%;
  }

  .col-establishments {
    width: 47%;
  }

  .col-radio {
    width: 15%;
  }

  .btn-select {
    padding: 0.4rem 0.6rem;
    font-size: 0.75rem;
  }

  .actions-container {
    flex-direction: column;
    width: 100%;
    max-width: 400px;
  }

  .btn-confirm,
  .btn-return {
    width: 100%;
  }
}

@media (max-width: 480px) {
  .page-title {
    font-size: 1.5rem;
  }

  .assignment-table {
    font-size: 0.75rem;
  }

  .col-operators {
    width: 18%;
  }

  .col-select {
    width: 15%;
  }

  .col-establishments {
    width: 50%;
  }

  .col-radio {
    width: 17%;
  }

  .btn-select {
    padding: 0.3rem 0.4rem;
    font-size: 0.65rem;
  }

  .radio-button {
    width: 20px;
    height: 20px;
  }
}
</style>