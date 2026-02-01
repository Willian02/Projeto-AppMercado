<template>
  <ion-page>
    <ion-header class="ion-no-border">
      <ion-toolbar class="toolbar-custom">
        <ion-title class="app-title">
          App<span class="highlight">Mercado</span>
        </ion-title>
        
        <ion-buttons slot="end">
          <ion-button color="primary" class="basket-icon-btn" @click="limparTudo">
            <ion-icon slot="icon-only" :icon="basketOutline"></ion-icon>
          </ion-button>
        </ion-buttons>
      </ion-toolbar>

      <div class="tabs-container">
        <ion-segment :value="filtroAtual" @ionChange="filtroAtual = $event.detail.value" mode="ios">
          <ion-segment-button value="faltam">
            <ion-label>A Comprar <ion-badge color="danger" v-if="contagemFaltam > 0">{{ contagemFaltam }}</ion-badge></ion-label>
          </ion-segment-button>
          <ion-segment-button value="pegos">
            <ion-label>No Carrinho <ion-badge color="success" v-if="contagemCarrinho > 0">{{ contagemCarrinho }}</ion-badge></ion-label>
          </ion-segment-button>
        </ion-segment>
      </div>
    </ion-header>

    <ion-content :fullscreen="true" class="content-bg">
      
      <div class="lista-container" v-if="itensFiltrados.length > 0">
        <ion-item-sliding v-for="item in itensFiltrados" :key="item.id" class="card-item">
          
          <ion-item lines="none" class="item-content" :class="{ 'item-checked': item.pegou }">
            <div 
              slot="start" 
              class="custom-checkbox" 
              :class="{ 'checked': item.pegou }"
              @click.stop="acaoDoCheckbox(item)"
            >
              <ion-icon :icon="checkmark" v-if="item.pegou"></ion-icon>
            </div>

            <ion-label class="ion-text-wrap" @click="editarItem(item)">
              <div class="item-header">
                <h2 class="produto-nome">{{ item.nome }}</h2>
                <span class="categoria-tag">{{ item.categoria }}</span>
              </div>
              
              <div class="item-footer">
                <div v-if="!item.pegou" class="status-pendente">
                  <ion-icon :icon="ellipse" style="font-size: 6px; color: var(--ion-color-warning)"></ion-icon>
                  Na prateleira
                </div>
                <div v-else class="status-ok">
                  <span class="qtd-badge">{{ item.quantidade }} un</span>
                  <span class="preco-total">R$ {{ (item.quantidade * item.valorUnitario).toFixed(2) }}</span>
                </div>
              </div>
            </ion-label>
          </ion-item>

          <ion-item-options side="end">
            <ion-item-option color="danger" @click="removerItem(item.id)">
              <ion-icon slot="icon-only" :icon="trash"></ion-icon>
            </ion-item-option>
          </ion-item-options>
        </ion-item-sliding>
      </div>

      <div v-else class="empty-state">
        <div class="empty-icon-bg">
          <ion-icon :icon="basketOutline"></ion-icon>
        </div>
        <h3>Lista Vazia</h3>
        <p>Adicione itens para começar suas compras.</p>
      </div>

      <div style="height: 100px;"></div>

    </ion-content>

    <div class="floating-footer" v-if="lista.length > 0">
      <div class="footer-info">
        <span class="label">Total Estimado</span>
        <span class="value">R$ {{ totalCarrinho.toFixed(2) }}</span>
      </div>
      <div class="footer-progress">
        <div class="progress-bar" :style="{ width: progressoPorcentagem + '%' }"></div>
      </div>
    </div>

    <ion-fab vertical="bottom" horizontal="end" slot="fixed" class="custom-fab">
      <ion-fab-button @click="abrirModalCriacao">
        <ion-icon :icon="add"></ion-icon>
      </ion-fab-button>
    </ion-fab>

    <ion-modal :is-open="modalCriacaoAberto" @didDismiss="modalCriacaoAberto = false" :initial-breakpoint="0.55" :breakpoints="[0, 0.55, 1]">
      <div class="modal-custom">
        <div class="modal-handle"></div>
        <ion-title class="ion-text-center ion-margin-bottom">Adicionar Produto</ion-title>
        
        <div class="input-group">
          <label>Nome do Produto</label>
          <ion-input v-model="form.nome" type="text" placeholder="Ex: Café em pó" class="custom-input"></ion-input>
        </div>

        <div class="input-group">
          <label>Categoria</label>
          <div class="chips-container">
            <ion-chip 
              v-for="cat in categoriasPopulares" 
              :key="cat"
              :color="form.categoria === cat ? 'primary' : 'medium'"
              :outline="form.categoria !== cat"
              @click="form.categoria = cat"
            >
              {{ cat }}
            </ion-chip>
          </div>
        </div>

        <ion-button expand="block" class="btn-primary-action" @click="salvarItemNaLista">
          Salvar na Lista
        </ion-button>
      </div>
    </ion-modal>

    <ion-modal :is-open="modalConferenciaAberto" @didDismiss="fecharConferencia" :initial-breakpoint="0.6" :breakpoints="[0, 0.6, 1]">
      <div class="modal-custom conferencia-modal">
        <div class="modal-header-conf">
          <ion-icon :icon="cart" class="icon-conf"></ion-icon>
          <h2>{{ itemEmConferencia?.nome }}</h2>
          <p>Confirme os valores</p>
        </div>

        <div class="grid-inputs">
          <div class="input-box">
            <label>Quantidade</label>
            <ion-input v-model.number="formConferencia.quantidade" type="number" inputmode="numeric" class="big-input"></ion-input>
          </div>
          <div class="input-box">
            <label>Preço Unitário</label>
            <ion-input v-model.number="formConferencia.valorUnitario" type="number" inputmode="decimal" step="0.01" class="big-input"></ion-input>
          </div>
        </div>

        <div class="total-preview">
          <span>Total do Item:</span>
          <strong>R$ {{ (formConferencia.quantidade * formConferencia.valorUnitario).toFixed(2) }}</strong>
        </div>

        <ion-button expand="block" color="success" class="btn-conferir" @click="confirmarNoCarrinho">
          <ion-icon slot="start" :icon="checkmarkCircle"></ion-icon>
          Colocar no Carrinho
        </ion-button>
      </div>
    </ion-modal>

  </ion-page>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue';
import { 
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent,
  IonList, IonItem, IonLabel, IonInput, IonButton, IonIcon, IonButtons,
  IonItemSliding, IonItemOptions, IonItemOption, IonBadge,
  IonFab, IonFabButton, IonModal, IonSegment, IonSegmentButton, IonChip
} from '@ionic/vue';
import { trash, add, trashOutline, basketOutline, basket, cart, checkmark, checkmarkCircle, ellipse } from 'ionicons/icons';

interface Produto { id: number; nome: string; quantidade: number; valorUnitario: number; pegou: boolean; categoria: string; }

const lista = ref<Produto[]>([]);
const filtroAtual = ref('faltam');
const modalCriacaoAberto = ref(false);
const editandoId = ref<number | null>(null);
const form = ref({ nome: '', categoria: 'Geral' });
const modalConferenciaAberto = ref(false);
const itemEmConferencia = ref<Produto | null>(null);
const formConferencia = ref({ quantidade: 1, valorUnitario: 0.0 });

const categoriasPopulares = ['Geral', 'Mercado', 'Hortifruti', 'Limpeza', 'Padaria', 'Carnes', 'Bebidas'];

const carregarDados = () => {
  const salvos = localStorage.getItem('minha-lista-mercado-v2');
  if (salvos) lista.value = JSON.parse(salvos);
};

watch(lista, () => localStorage.setItem('minha-lista-mercado-v2', JSON.stringify(lista.value)), { deep: true });

onMounted(() => carregarDados());

const itensFiltrados = computed(() => {
  if (filtroAtual.value === 'faltam') return lista.value.filter(i => !i.pegou);
  if (filtroAtual.value === 'pegos') return lista.value.filter(i => i.pegou);
  return lista.value;
});

const totalCarrinho = computed(() => lista.value.filter(i => i.pegou).reduce((acc, i) => acc + (i.quantidade * i.valorUnitario), 0));
const contagemCarrinho = computed(() => lista.value.filter(i => i.pegou).length);
const contagemFaltam = computed(() => lista.value.filter(i => !i.pegou).length);
const progressoPorcentagem = computed(() => {
  if (lista.value.length === 0) return 0;
  return (contagemCarrinho.value / lista.value.length) * 100;
});

const abrirModalCriacao = () => { editandoId.value = null; form.value = { nome: '', categoria: 'Geral' }; modalCriacaoAberto.value = true; };

const editarItem = (item: Produto) => {
  if (item.pegou) { acaoDoCheckbox(item); return; }
  editandoId.value = item.id; form.value = { nome: item.nome, categoria: item.categoria }; modalCriacaoAberto.value = true;
};

const salvarItemNaLista = () => {
  if (!form.value.nome) return;
  if (editandoId.value) {
    const index = lista.value.findIndex(i => i.id === editandoId.value);
    if (index !== -1) { lista.value[index].nome = form.value.nome; lista.value[index].categoria = form.value.categoria; }
  } else {
    lista.value.push({ id: Date.now(), nome: form.value.nome, quantidade: 1, valorUnitario: 0, categoria: form.value.categoria, pegou: false });
  }
  modalCriacaoAberto.value = false;
};

const acaoDoCheckbox = (item: Produto) => {
  if (item.pegou) { item.pegou = false; }
  else { itemEmConferencia.value = item; formConferencia.value = { quantidade: item.quantidade > 0 ? item.quantidade : 1, valorUnitario: item.valorUnitario }; modalConferenciaAberto.value = true; }
};

const fecharConferencia = () => { modalConferenciaAberto.value = false; itemEmConferencia.value = null; };

const confirmarNoCarrinho = () => {
  if (itemEmConferencia.value) {
    itemEmConferencia.value.quantidade = formConferencia.value.quantidade;
    itemEmConferencia.value.valorUnitario = formConferencia.value.valorUnitario;
    itemEmConferencia.value.pegou = true;
  }
  fecharConferencia();
};

const removerItem = (id: number) => { lista.value = lista.value.filter(i => i.id !== id); };

const limparTudo = () => { if (confirm('Limpar lista?')) lista.value = []; };
</script>

<style scoped>
.content-bg { --background: var(--ion-background-color); }

.toolbar-custom { 
  --background: var(--ion-background-color); 
  padding-top: calc(10px + var(--ion-safe-area-top)); 
  padding-bottom: 10px;
}

.app-title { font-weight: 800; font-size: 1.5rem; color: var(--ion-color-dark); }
.highlight { color: var(--ion-color-primary); }

.basket-icon-btn { --opacity: 1; font-size: 1.2rem; margin-right: 8px; }

.tabs-container { padding: 0 16px 10px 16px; background: var(--ion-background-color); }

.lista-container { padding: 10px 16px; }
.card-item { margin-bottom: 12px; border-radius: 16px; overflow: visible; background: transparent; }
.item-content {
  --background: var(--ion-item-background);
  --padding-start: 12px;
  --inner-padding-end: 12px;
  border-radius: 16px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
  transition: all 0.2s ease;
}
.item-checked { opacity: 0.8; --background: var(--ion-color-light); }

.custom-checkbox {
  width: 24px; height: 24px; border-radius: 8px; border: 2px solid var(--ion-color-medium);
  margin-right: 16px; display: flex; align-items: center; justify-content: center;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}
.custom-checkbox.checked {
  background: var(--ion-color-primary); border-color: var(--ion-color-primary); color: white;
}

.item-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 4px; }
.produto-nome { font-size: 1.1rem; font-weight: 600; color: var(--ion-text-color); margin: 0; }
.item-checked .produto-nome { text-decoration: line-through; color: var(--ion-color-medium); }
.categoria-tag { font-size: 0.7rem; background: var(--ion-color-light-shade); color: var(--ion-color-medium); padding: 2px 8px; border-radius: 12px; text-transform: uppercase; font-weight: 700; letter-spacing: 0.5px; }

.item-footer { display: flex; align-items: center; font-size: 0.9rem; margin-top: 4px; }
.status-pendente { color: var(--ion-color-medium); display: flex; align-items: center; gap: 6px; }
.status-ok { display: flex; gap: 10px; align-items: center; }
.qtd-badge { background: var(--ion-color-light-shade); padding: 2px 8px; border-radius: 6px; font-weight: 600; font-size: 0.8rem; }
.preco-total { color: var(--ion-color-primary); font-weight: 700; }

.empty-state { text-align: center; margin-top: 60px; padding: 20px; }
.empty-icon-bg {
  width: 80px; height: 80px; background: var(--ion-color-light); border-radius: 50%;
  display: flex; align-items: center; justify-content: center; margin: 0 auto 20px auto;
}
.empty-icon-bg ion-icon { font-size: 40px; color: var(--ion-color-medium); opacity: 0.5; }
.empty-state h3 { font-weight: 700; color: var(--ion-text-color); }
.empty-state p { color: var(--ion-color-medium); }

.floating-footer {
  position: fixed; 
  bottom: calc(20px + var(--ion-safe-area-bottom)); 
  left: 16px; 
  right: 80px; 
  background: var(--ion-color-dark); color: white;
  padding: 12px 20px; border-radius: 16px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.2);
  display: flex; flex-direction: column; justify-content: center;
  z-index: 100;
}
.footer-info { display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; }
.footer-info .label { font-size: 0.8rem; opacity: 0.8; text-transform: uppercase; letter-spacing: 1px; }
.footer-info .value { font-size: 1.2rem; font-weight: 700; color: var(--ion-color-primary); }
.footer-progress { height: 4px; background: rgba(255,255,255,0.1); border-radius: 2px; overflow: hidden; }
.progress-bar { height: 100%; background: var(--ion-color-primary); transition: width 0.3s ease; }

.custom-fab { 
  margin-bottom: calc(10px + var(--ion-safe-area-bottom)); 
}

.modal-custom { 
  padding: 20px; 
  padding-top: calc(20px + var(--ion-safe-area-top));
  background: var(--ion-background-color); 
  height: 100%; display: flex; flex-direction: column; 
}
.modal-handle { width: 40px; height: 4px; background: var(--ion-color-medium); opacity: 0.3; border-radius: 2px; margin: 0 auto 20px auto; }

.input-group { margin-bottom: 20px; }
.input-group label { display: block; font-size: 0.9rem; font-weight: 600; color: var(--ion-color-medium); margin-bottom: 8px; }
.custom-input { --padding-start: 16px; --background: var(--ion-item-background); border-radius: 12px; border: 1px solid var(--ion-color-light-shade); }

.chips-container { display: flex; flex-wrap: wrap; gap: 8px; }

.btn-primary-action { margin-top: auto; margin-bottom: 20px; --border-radius: 12px; font-weight: 700; }

.modal-header-conf { text-align: center; margin-bottom: 30px; }
.icon-conf { font-size: 48px; color: var(--ion-color-primary); margin-bottom: 10px; background: var(--ion-color-light); padding: 15px; border-radius: 50%; }
.grid-inputs { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 20px; }
.input-box label { font-size: 0.8rem; color: var(--ion-color-medium); font-weight: 600; display: block; margin-bottom: 5px; }
.big-input { --background: var(--ion-item-background); font-size: 1.5rem; font-weight: 700; text-align: center; border: 1px solid var(--ion-color-light-shade); border-radius: 12px; }

.total-preview { text-align: center; margin: 20px 0; padding: 15px; background: var(--ion-color-light); border-radius: 12px; }
.total-preview span { display: block; font-size: 0.9rem; color: var(--ion-color-medium); }
.total-preview strong { font-size: 1.8rem; color: var(--ion-color-dark); }
</style>