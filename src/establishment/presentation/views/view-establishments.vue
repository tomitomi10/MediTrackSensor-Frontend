<template>
  <div class="establishments-container">
    <!-- Título principal -->
    <h1 class="establishments-title">{{ $t('establishment.establishments') }}</h1>

    <!-- Tabla de establecimientos -->
    <div class="table-wrapper">
      <table class="establishments-table">
        <thead>
        <tr>
          <th class="col-name">{{ $t('common.name') || 'NAME' }}</th>
          <th class="col-ubication">{{ $t('common.ubication') || 'UBICATION' }}</th>
          <th class="col-actions"></th>
        </tr>
        </thead>
        <tbody>
        <tr v-for="establishment in establishments" :key="establishment.id">
          <td class="establishment-name">{{ establishment.name }}</td>
          <td class="establishment-ubication">{{ establishment.ubication }}</td>
          <td class="establishment-action">
            <button
                @click="viewDetails(establishment.id)"
                class="btn-view"
                :title="$t('common.view') || 'View'"
                aria-label="View establishment details"
            >
              <i class="pi pi-eye"></i>
            </button>
          </td>
        </tr>
        </tbody>
      </table>
    </div>

    <!-- Botones de acción -->
    <div class="actions-container">
      <button @click="goBack" class="btn-return">
        {{ $t('common.return') || 'RETURN' }}
      </button>
    </div>

    <!-- Selector de idioma -->
    <div class="language-selector">
      <button
          @click="changeLanguage('en')"
          :class="{ active: $i18n.locale === 'en' }"
          class="lang-btn"
      >
        EN
      </button>
      <span class="lang-separator">|</span>
      <button
          @click="changeLanguage('es')"
          :class="{ active: $i18n.locale === 'es' }"
          class="lang-btn"
      >
        ES
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { useI18n } from 'vue-i18n';

const router = useRouter();
const { locale } = useI18n();

// Mock data - reemplazar con llamada a servicio
const establishments = ref([
  {
    id: 1,
    name: 'Hospital Nacional San Martín',
    ubication: 'Cercado de Lima'
  },
  {
    id: 2,
    name: 'Hospital Regional Santa Rosa',
    ubication: 'Surquillo, Lima'
  },
  {
    id: 3,
    name: 'Hospital General Los Olivos',
    ubication: 'Los Olivos, Lima'
  },
  {
    id: 4,
    name: 'Hospital Regional Valle Verde',
    ubication: 'Arequipa'
  },
  {
    id: 5,
    name: 'Clínica MediSalud',
    ubication: 'San Isidro, Lima'
  },
  {
    id: 6,
    name: 'Clínica HealthCare Perú',
    ubication: 'Miraflores, Lima'
  },
  {
    id: 7,
    name: 'Clínica Vida Plena',
    ubication: 'San Borja, Lima'
  }
]);

// Métodos
const viewDetails = (establishmentId) => {
  console.log('Ver detalles del establecimiento:', establishmentId);
  // Redirigir a la vista de detalles
  // router.push({ name: 'establishment-detail', params: { id: establishmentId } });
};

const goBack = () => {
  router.back();
};

const changeLanguage = (lang) => {
  locale.value = lang;
};

onMounted(() => {
  // Aquí cargar los establecimientos desde el servicio
  // loadEstablishments();
});
</script>

<style scoped>
.establishments-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  padding: 2rem;
  background-color: #f5f5f5;
  min-height: 100vh;
}

/* Título */
.establishments-title {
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

.establishments-table {
  width: 100%;
  border-collapse: collapse;
  background-color: white;
}

.establishments-table thead {
  background-color: #f9f9f9;
  border-bottom: 2px solid #ddd;
}

.establishments-table th {
  padding: 1rem;
  text-align: center;
  font-size: 0.95rem;
  font-weight: 700;
  color: #2c3e50;
  letter-spacing: 0.5px;
}

.col-name {
  width: 40%;
}

.col-ubication {
  width: 50%;
}

.col-actions {
  width: 10%;
}

.establishments-table tbody tr {
  border-bottom: 1px solid #efefef;
  transition: background-color 0.3s ease;
}

.establishments-table tbody tr:hover {
  background-color: #fafafa;
}

.establishments-table td {
  padding: 1rem;
  text-align: center;
  color: #555;
}

.establishment-name,
.establishment-ubication {
  font-weight: 500;
  color: #ff9500;
}

.establishment-action {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Botón Ver */
.btn-view {
  background-color: transparent;
  border: none;
  cursor: pointer;
  font-size: 1.3rem;
  color: #2c3e50;
  padding: 0.5rem;
  border-radius: 4px;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-view:hover {
  background-color: #f0f0f0;
  color: #ff9500;
  transform: scale(1.1);
}

.btn-view:active {
  transform: scale(0.95);
}

/* Contenedor de acciones */
.actions-container {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
}

/* Botón Return */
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
  .establishments-container {
    padding: 1rem;
    gap: 1.5rem;
  }

  .establishments-title {
    font-size: 1.8rem;
  }

  .establishments-table {
    font-size: 0.9rem;
  }

  .establishments-table th,
  .establishments-table td {
    padding: 0.75rem 0.5rem;
  }

  .col-name {
    width: 35%;
  }

  .col-ubication {
    width: 50%;
  }

  .col-actions {
    width: 15%;
  }

  .btn-return {
    padding: 0.6rem 1.5rem;
    font-size: 0.85rem;
  }
}

@media (max-width: 480px) {
  .establishments-title {
    font-size: 1.5rem;
  }

  .establishments-table {
    font-size: 0.8rem;
  }

  .col-name {
    width: 30%;
  }

  .col-ubication {
    width: 55%;
  }

  .col-actions {
    width: 15%;
  }

  .btn-view {
    font-size: 1rem;
  }
}
</style>