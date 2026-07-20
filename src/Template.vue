<template>
  <div class="app-container">
    
    <!-- BARRA LATERAL (SIDEBAR) -->
    <aside class="sidebar">
      <!-- Logo -->
      <div class="logo">
        <h2>PROJETO MZ</h2>
        <span class="subtitle">SEMPRE EM BETA</span>
      </div>

      <!-- Links do Menu -->
      <nav class="menu-list">
        <div v-for="(item, index) in menus" :key="index" class="menu-group">
          
          <!-- Se tiver submenus (MZ STORE, Campeonatos) -->
          <div v-if="item.submenus" class="menu-item has-sub" @click="toggleMenu(index)">
            <!-- Ícones nativos (Setinhas): ▼ se aberto, ▶ se fechado -->
            <span class="icon">{{ item.isOpen ? '▼' : '▶' }}</span>
            <span class="menu-title">{{ item.name }}</span>
          </div>

          <!-- Se for um link simples (Início, Criadores, Parceiros, Contato) -->
          <div v-else class="menu-item-link" @click="selecionarPagina(item.name)">
            <span class="menu-title normal-link" :class="{ 'active': paginaAtiva === item.name }">
              {{ item.name }}
            </span>
          </div>

          <!-- Submenus -->
          <ul v-if="item.submenus && item.isOpen" class="submenu-list">
            <li 
              v-for="(sub, subIndex) in item.submenus" 
              :key="subIndex"
              @click.stop="selecionarPagina(sub.name)"
              class="submenu-item"
              :class="{ 'active-sub': paginaAtiva === sub.name }"
            >
              {{ sub.name }}
            </li>
          </ul>

        </div>
      </nav>
    </aside>

    <!-- ÁREA DE CONTEÚDO (Lado Direito Dinâmico) -->
    <main class="content-area">
      
      <!-- TELA: CRIADORES -->
      <div v-if="paginaAtiva === 'Criadores'" class="dynamic-content">
        <header class="header-info">
          <p>Esse espaço é dedicado para os criadores que querem deixar sua Livery ou mod registrado no site de forma gratuita!</p>
        </header>

        <div class="button-container">
          <button class="btn-action">ADICIONE JÁ</button>
        </div>
      </div>

      <!-- TELA: NOTÍCIAS -->
      <div v-else-if="paginaAtiva === 'Notícias'" class="dynamic-content">
        <header class="header-info">
          <h2>Acompanhar as principais notícias</h2>
          <p class="subtitle-news">Fique por dentro de todas as novidades e atualizações do Projeto MZ.</p>
        </header>

        <!-- Feed de notícias demonstrativo -->
        <div class="news-container">
          <div class="news-card">
            <span class="news-tag">NOVIDADE</span>
            <h3>Nova temporada da PMZ Racing anunciada!</h3>
            <p>Confira o calendário completo e saiba como se inscrever para as próximas etapas.</p>
          </div>
          
          <div class="news-card">
            <span class="news-tag atualizacao">ATUALIZAÇÃO</span>
            <h3>Melhorias no sistema do MZ Bank</h3>
            <p>Implementamos melhorias de desempenho e novas ferramentas para otimizar suas transações.</p>
          </div>
        </div>
      </div>

      <!-- TELA GENÉRICA (Para as outras páginas que você criar no futuro) -->
      <div v-else class="dynamic-content generic-page">
        <h2>{{ paginaAtiva }}</h2>
        <p>Conteúdo da página {{ paginaAtiva }} em desenvolvimento...</p>
      </div>

      <!-- Rodapé com o ano atual -->
      <footer class="footer">
        © 2026 Projeto MZ
      </footer>
    </main>

  </div>
</template>

<script setup>
import { ref } from 'vue';

// Controla qual página está ativa na área central
const paginaAtiva = ref('Criadores');

// Dados dos menus e submenus
const menus = ref([
  { name: 'Início' },
  { name: 'Criadores' },
  {
    name: 'MZ STORE',
    isOpen: false,
    submenus: [
      { name: 'Notícias' },
      { name: 'RRS - Mobile' },
      { name: 'MZ Bank' },
      { name: 'MZ BANK' },
      { name: 'PMZ Racing' }
    ]
  },
  {
    name: 'Campeonatos',
    isOpen: false,
    submenus: [
      { name: 'Assista Grátis' }
    ]
  },
  { name: 'Parceiros' },
  { name: 'Contato' }
]);

// Abre/fecha o submenu clicado
const toggleMenu = (index) => {
  menus.value[index].isOpen = !menus.value[index].isOpen;
};

// Altera a página ativa central ao clicar
const selecionarPagina = (nomeDaPagina) => {
  paginaAtiva.value = nomeDaPagina;
};
</script>

<style>
/* Reset básico para ocupar a tela toda */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', sans-serif;
  background-color: #040d21; /* Azul escuro do fundo */
  color: #ffffff;
  overflow: hidden;
}

/* Layout dividido em duas colunas */
.app-container {
  display: flex;
  height: 100vh;
  width: 100vw;
}

/* --- SIDEBAR STYLE --- */
.sidebar {
  width: 260px;
  background-color: #111111; /* Preto da barra lateral */
  padding: 30px 20px;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #222;
}

.logo {
  text-align: left;
  margin-bottom: 40px;
  padding-left: 10px;
}

.logo h2 {
  font-size: 22px;
  font-weight: 800;
  letter-spacing: 1.5px;
  color: #ffffff;
}

.logo .subtitle {
  font-size: 10px;
  color: #888888;
  letter-spacing: 1px;
}

.menu-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

/* Estilo para itens com submenus */
.menu-item {
  display: flex;
  align-items: center;
  padding: 8px 10px;
  cursor: pointer;
  color: #ffffff;
  font-weight: bold;
  font-size: 15px;
}

/* Estilo para links simples */
.menu-item-link {
  display: block;
  padding: 8px 10px;
  cursor: pointer;
  color: #ffffff;
  font-weight: bold;
  font-size: 15px;
}

.menu-item:hover, .menu-item-link:hover {
  background-color: #1e1e1e;
  border-radius: 4px;
}

/* Feedback visual de qual item/link simples está ativo */
.normal-link.active {
  color: #42b883; /* Cor verde para indicar seleção */
}

/* Alinhamento para os itens sem ícone ficarem alinhados com os outros */
.normal-link {
  padding-left: 20px;
}

/* Ícone de seta */
.icon {
  font-size: 10px;
  margin-right: 10px;
  color: #888888;
  width: 10px;
  display: inline-block;
}

/* Lista de Submenus */
.submenu-list {
  list-style: none;
  padding-left: 30px;
  margin-top: 5px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.submenu-item {
  color: #aaaaaa;
  font-size: 14px;
  padding: 4px 0;
  cursor: pointer;
}

.submenu-item:hover {
  color: #ffffff;
}

/* Estilo do submenu ativo */
.submenu-item.active-sub {
  color: #42b883;
  font-weight: bold;
}

/* --- ÁREA DE CONTEÚDO (AZUL) --- */
.content-area {
  flex: 1;
  background-color: #040c1e; /* Fundo azul escuro */
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between; /* Mantém o rodapé embaixo */
  padding: 40px;
}

/* Div container para as telas dinâmicas ocuparem o espaço vertical correto */
.dynamic-content {
  flex: 1;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 40px;
}

.header-info {
  text-align: center;
  max-width: 800px;
}

.header-info h2 {
  font-size: 28px;
  margin-bottom: 10px;
  letter-spacing: 0.5px;
}

.header-info p {
  font-size: 18px;
  font-weight: bold;
  letter-spacing: 0.5px;
  line-height: 1.5;
}

.subtitle-news {
  color: #888888;
  font-weight: normal !important;
  font-size: 15px !important;
}

/* Botão Adicione Já */
.button-container {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
}

.btn-action {
  background-color: transparent;
  color: #ffffff;
  border: 2px solid #ffffff;
  padding: 15px 120px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-action:hover {
  background-color: #ffffff;
  color: #040c1e;
}

/* --- SEÇÃO DE NOTÍCIAS --- */
.news-container {
  display: flex;
  flex-direction: column;
  gap: 20px;
  width: 100%;
  max-width: 800px;
  overflow-y: auto;
  max-height: 450px;
  padding-right: 10px;
}

/* Card das Notícias */
.news-card {
  background-color: #081530;
  border: 1px solid #142850;
  border-radius: 8px;
  padding: 20px;
  text-align: left;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.news-card:hover {
  transform: translateY(-2px);
  border-color: #42b883;
}

.news-card h3 {
  font-size: 18px;
  margin: 10px 0 5px 0;
}

.news-card p {
  font-size: 14px;
  color: #aaaaaa;
  line-height: 1.4;
}

.news-tag {
  background-color: #42b883;
  color: #040c1e;
  font-size: 11px;
  font-weight: bold;
  padding: 3px 8px;
  border-radius: 3px;
}

.news-tag.atualizacao {
  background-color: #00adb5;
  color: #ffffff;
}

/* Tela Genérica */
.generic-page {
  justify-content: center;
}

/* Rodapé */
.footer {
  font-size: 12px;
  color: #888888;
  margin-top: 20px;
}
</style>