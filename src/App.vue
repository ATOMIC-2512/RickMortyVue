<script setup>
import { computed, ref, watch } from 'vue'
import imageRickMorty from './img/rick-morty.png'
import './App.css'

const API_URL = 'https://rickandmortyapi.com/api/character'

const statusLabels = {
  Alive: 'Vivo',
  Dead: 'Muerto',
  unknown: 'Desconocido',
}

const genderLabels = {
  Female: 'Femenino',
  Male: 'Masculino',
  Genderless: 'Sin género',
  unknown: 'Desconocido',
}

const characters = ref([])
const searchInput = ref('')
const searchTerm = ref('')
const currentPage = ref(1)
const totalPages = ref(1)
const totalCharacters = ref(0)
const loading = ref(false)
const error = ref('')
const noResults = ref(false)
const hasLoaded = ref(false)
const retryCount = ref(0)

const skeletonItems = Array.from({ length: 8 }, (_, index) => index)

function getPageItems(pageCount, pageNumber) {
  if (pageCount <= 7) {
    return Array.from({ length: pageCount }, (_, index) => index + 1)
  }

  let start = Math.max(2, pageNumber - 1)
  let end = Math.min(pageCount - 1, pageNumber + 1)

  if (pageNumber <= 2) end = 3
  if (pageNumber >= pageCount - 1) start = pageCount - 2

  const pages = [1]
  if (start > 2) pages.push('…')
  for (let page = start; page <= end; page += 1) pages.push(page)
  if (end < pageCount - 1) pages.push('…')
  pages.push(pageCount)

  return pages
}

const pageItems = computed(() => getPageItems(totalPages.value, currentPage.value))

watch(
  () => [hasLoaded.value, currentPage.value, searchTerm.value, retryCount.value],
  ([isLoaded, page, term], _previousValues, onCleanup) => {
    if (!isLoaded) return

    const controller = new AbortController()
    onCleanup(() => controller.abort())

    async function loadCharacters() {
      const params = new URLSearchParams({ page: String(page) })
      if (term) params.set('name', term)

      try {
        const response = await fetch(`${API_URL}/?${params.toString()}`, {
          signal: controller.signal,
        })
        const data = await response.json()

        if (!response.ok) {
          if (response.status === 404 && term) {
            characters.value = []
            totalPages.value = 0
            totalCharacters.value = 0
            noResults.value = true
            return
          }

          throw new Error(data.error || 'No se pudieron cargar los personajes.')
        }

        characters.value = data.results || []
        totalPages.value = data.info?.pages || 1
        totalCharacters.value = data.info?.count || 0
      } catch (requestError) {
        if (requestError.name !== 'AbortError') {
          error.value = requestError.message || 'No fue posible conectar con la API.'
          characters.value = []
          totalPages.value = 0
          totalCharacters.value = 0
        }
      } finally {
        if (!controller.signal.aborted) loading.value = false
      }
    }

    loadCharacters()
  },
)

function scrollToTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function startExploring() {
  loading.value = true
  error.value = ''
  noResults.value = false
  hasLoaded.value = true
}

function handleSearch() {
  const previousTerm = searchTerm.value
  const previousPage = currentPage.value
  const nextTerm = searchInput.value.trim()

  if (nextTerm === searchTerm.value && currentPage.value === 1 && !error.value && !noResults.value) {
    return
  }

  loading.value = true
  error.value = ''
  noResults.value = false
  currentPage.value = 1
  searchTerm.value = nextTerm
  hasLoaded.value = true

  if (nextTerm === previousTerm && previousPage === 1) {
    retryCount.value += 1
  }
}

function clearSearch() {
  const previousTerm = searchTerm.value
  const previousPage = currentPage.value
  searchInput.value = ''
  if (searchTerm.value === '' && currentPage.value === 1 && !error.value && !noResults.value) {
    return
  }

  loading.value = true
  error.value = ''
  noResults.value = false
  searchTerm.value = ''
  currentPage.value = 1
  hasLoaded.value = true

  if (previousTerm === '' && previousPage === 1) {
    retryCount.value += 1
  }
}

function handlePageChange(page) {
  if (page < 1 || page > totalPages.value || page === currentPage.value || loading.value) {
    return
  }

  loading.value = true
  error.value = ''
  noResults.value = false
  currentPage.value = page
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function retryLoading() {
  loading.value = true
  error.value = ''
  noResults.value = false
  retryCount.value += 1
}
</script>

<template>
  <div class="app-shell">
    <div class="ambient-glow ambient-glow-one" aria-hidden="true"></div>
    <div class="ambient-glow ambient-glow-two" aria-hidden="true"></div>

    <header class="site-header">
      <a
        class="brand"
        href="#inicio"
        aria-label="Rick and Morty Explorer, inicio"
        @click.prevent="scrollToTop"
      >
        <span class="brand-symbol" aria-hidden="true">
          <span></span>
        </span>
        <span class="brand-copy">
          <strong>RICK <span>&amp; MORTY</span></strong>
          <small>MULTIVERSE EXPLORER</small>
        </span>
      </a>

      <div class="connection-status">
        <span class="connection-dot"></span>
        <span>Explorador interdimensional</span>
      </div>
    </header>

    <main id="inicio" class="main-content">
      <section class="hero" :class="{ 'hero-compact': hasLoaded }">
        <div class="hero-copy">
          <div class="eyebrow">
            <span class="eyebrow-line"></span>
            BASE DE DATOS MULTIVERSAL
          </div>
          <h1>
            Hay infinitos universos.
            <span>Empieza por este.</span>
          </h1>
          <p class="hero-description">
            Viaja por dimensiones, conoce formas de vida extraordinarias y encuentra a tus personajes favoritos de Rick y Morty.
          </p>

          <button
            v-if="!hasLoaded"
            type="button"
            class="primary-button hero-button"
            @click="startExploring"
          >
            Explorar personajes
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M5 12h14M13 5l7 7-7 7"></path>
            </svg>
          </button>

          <div class="hero-facts" aria-label="Información del explorador">
            <div class="hero-fact">
              <span class="fact-icon">✳</span>
              <span><strong>Multiverso</strong><small>Sin límites</small></span>
            </div>
            <div class="fact-divider"></div>
            <div class="hero-fact">
              <span class="fact-icon fact-icon-ring">◎</span>
              <span><strong>Datos en vivo</strong><small>API oficial</small></span>
            </div>
          </div>
        </div>

        <div class="hero-visual" aria-label="Ilustración de Rick y Morty">
          <div class="portal portal-back"></div>
          <div class="portal portal-front"></div>
          <div class="visual-orbit orbit-one"></div>
          <div class="visual-orbit orbit-two"></div>
          <img :src="imageRickMorty" alt="Rick y Morty explorando el multiverso" />
          <div class="floating-label floating-label-top">
            <span class="floating-label-dot"></span> DIMENSIÓN C-137
          </div>
          <div class="floating-label floating-label-bottom">
            <span>✦</span> WUBBA LUBBA DUB DUB!
          </div>
        </div>
      </section>

      <section class="explorer-section" aria-labelledby="explorer-title">
        <div class="section-heading">
          <div>
            <div class="eyebrow"><span class="eyebrow-line"></span> ARCHIVO INTERDIMENSIONAL</div>
            <h2 id="explorer-title">Explora el <span>multiverso</span></h2>
            <p>Busca, descubre y conoce cada detalle de sus habitantes.</p>
          </div>
          <div
            v-if="hasLoaded && !loading && !error && !noResults"
            class="total-counter"
          >
            <strong>{{ totalCharacters.toLocaleString('es-MX') }}</strong>
            <span>personajes encontrados</span>
          </div>
        </div>

        <template v-if="hasLoaded">
          <form class="search-form" role="search" @submit.prevent="handleSearch">
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <circle cx="10.8" cy="10.8" r="6.8"></circle>
              <path d="m16 16 4.5 4.5"></path>
            </svg>
            <input
              v-model="searchInput"
              type="search"
              name="character-search"
              placeholder="Busca por nombre... ej. Rick, Morty, Summer"
              aria-label="Buscar personajes por nombre"
            />
            <button
              v-if="searchInput"
              type="button"
              class="clear-search"
              aria-label="Borrar texto de búsqueda"
              title="Borrar texto"
              @click="searchInput = ''"
            >
              ×
            </button>
            <button class="primary-button search-button" type="submit" :disabled="loading">
              Buscar
              <span class="search-button-icon">
                <svg viewBox="0 0 24 24" aria-hidden="true">
                  <circle cx="10.8" cy="10.8" r="6.8"></circle>
                  <path d="m16 16 4.5 4.5"></path>
                </svg>
              </span>
            </button>
          </form>
          <div class="search-meta">
            <span>Busca por nombre en todo el universo</span>
            <button v-if="searchTerm" type="button" class="reset-search" @click="clearSearch">
              Limpiar búsqueda <span>×</span>
            </button>
          </div>
        </template>

        <div v-else class="launch-panel">
          <div class="launch-panel-icon">
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <circle cx="10.8" cy="10.8" r="6.8"></circle>
              <path d="m16 16 4.5 4.5"></path>
            </svg>
          </div>
          <div>
            <strong>Todo el multiverso, en un solo lugar</strong>
            <p>Consulta personajes en tiempo real, busca por nombre y navega entre páginas.</p>
          </div>
          <div class="launch-tags" aria-label="Funciones disponibles">
            <span>BUSCADOR</span>
            <span>PAGINACIÓN</span>
            <span>DETALLES</span>
          </div>
        </div>

        <div v-if="error" class="feedback-panel error-panel" role="alert">
          <span class="feedback-symbol">!</span>
          <div><strong>No se pudo conectar</strong><p>{{ error }}</p></div>
          <button type="button" class="secondary-button" @click="retryLoading">
            Volver a intentar
          </button>
        </div>

        <div v-if="loading" class="character-grid" aria-label="Cargando personajes" aria-busy="true">
          <div v-for="item in skeletonItems" :key="item" class="skeleton-card">
            <div class="skeleton-image"></div>
            <div class="skeleton-line skeleton-line-title"></div>
            <div class="skeleton-line"></div>
            <div class="skeleton-line skeleton-line-short"></div>
          </div>
        </div>

        <div v-if="!loading && noResults" class="feedback-panel empty-panel">
          <span class="empty-emoji">🛸</span>
          <h3>No encontramos a ese personaje</h3>
          <p>Prueba con otro nombre o limpia la búsqueda para volver al archivo completo.</p>
          <button type="button" class="primary-button" @click="clearSearch">
            Ver todos los personajes
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M5 12h14M13 5l7 7-7 7"></path>
            </svg>
          </button>
        </div>

        <template v-if="!loading && !error && !noResults && hasLoaded && characters.length > 0">
          <div class="results-toolbar">
            <p>
              Mostrando <strong>{{ characters.length }}</strong> personajes<span v-if="searchTerm">
                para <strong>“{{ searchTerm }}”</strong>
              </span>
            </p>
            <span class="page-indicator">PÁGINA {{ currentPage }} <i></i> {{ totalPages }}</span>
          </div>

          <div class="character-grid">
            <article v-for="character in characters" :key="character.id" class="character-card">
              <div class="card-art">
                <span class="character-id">N.º {{ String(character.id).padStart(3, '0') }}</span>
                <img
                  :src="character.image"
                  :alt="character.name"
                  class="character-image"
                  loading="lazy"
                />
                <span :class="['status-pill', `status-${character.status.toLowerCase()}`]">
                  <span class="status-dot"></span>
                  {{ statusLabels[character.status] || character.status }}
                </span>
              </div>

              <div class="card-content">
                <div class="card-title-row">
                  <h3 :title="character.name">{{ character.name }}</h3>
                  <span
                    class="gender-symbol"
                    :title="genderLabels[character.gender] || character.gender"
                  >
                    {{ character.gender === 'Male' ? '♂' : character.gender === 'Female' ? '♀' : '◈' }}
                  </span>
                </div>
                <p class="character-species">
                  {{ character.species }}<span v-if="character.type"> · {{ character.type }}</span>
                </p>

                <div class="card-divider"></div>

                <div class="character-detail">
                  <span class="detail-label"><span class="detail-icon">⌖</span> ORIGEN</span>
                  <p :title="character.origin?.name || 'Desconocido'">
                    {{ character.origin?.name || 'Desconocido' }}
                  </p>
                </div>
                <div class="character-detail">
                  <span class="detail-label"><span class="detail-icon detail-icon-location">⌁</span> ÚLTIMA UBICACIÓN</span>
                  <p :title="character.location?.name || 'Desconocida'">
                    {{ character.location?.name || 'Desconocida' }}
                  </p>
                </div>
              </div>
            </article>
          </div>

          <nav v-if="totalPages > 1" class="pagination" aria-label="Paginación de personajes">
            <button
              type="button"
              class="page-arrow"
              :disabled="currentPage === 1 || loading"
              aria-label="Página anterior"
              @click="handlePageChange(currentPage - 1)"
            >
              <svg viewBox="0 0 24 24" aria-hidden="true" class="arrow-left">
                <path d="M5 12h14M13 5l7 7-7 7"></path>
              </svg>
              <span>Anterior</span>
            </button>

            <div class="page-numbers">
              <template v-for="(page, index) in pageItems" :key="page === '…' ? `ellipsis-${index}` : page">
                <span v-if="page === '…'" class="page-ellipsis" aria-hidden="true">…</span>
                <button
                  v-else
                  type="button"
                  :class="['page-number', { active: page === currentPage }]"
                  :disabled="loading"
                  :aria-label="`Ir a la página ${page}`"
                  :aria-current="page === currentPage ? 'page' : undefined"
                  @click="handlePageChange(page)"
                >
                  {{ page }}
                </button>
              </template>
            </div>

            <button
              type="button"
              class="page-arrow page-arrow-next"
              :disabled="currentPage === totalPages || loading"
              aria-label="Página siguiente"
              @click="handlePageChange(currentPage + 1)"
            >
              <span>Siguiente</span>
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M5 12h14M13 5l7 7-7 7"></path>
              </svg>
            </button>
          </nav>
          <p v-if="totalPages > 1" class="pagination-caption">
            Explorando página {{ currentPage }} de {{ totalPages }}
          </p>
        </template>
      </section>
    </main>

    <footer class="site-footer">
      <a class="footer-brand" href="#inicio" @click.prevent="scrollToTop">
        RICK <span>&amp; MORTY</span>
      </a>
      <p>Hecho para exploradores de todas las dimensiones.</p>
      <span class="footer-credit">DATOS DE RICKANDMORTYAPI.COM</span>
    </footer>
  </div>
</template>
