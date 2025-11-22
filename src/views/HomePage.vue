<template>
  <ion-page>
    <!-- Header -->
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Crypto Ranks</ion-title>
        <ion-buttons slot="end">
          <ion-button @click="refreshData()"> Refresh </ion-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <!-- Header -->
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Crypto Ranks</ion-title>
          <ion-buttons slot="end">
            <ion-button @click="refreshData()"> Refresh </ion-button>
          </ion-buttons>
        </ion-toolbar>
      </ion-header>

      <!-- Refresher -->
      <ion-refresher slot="fixed" @ionRefresh="handleRefresh($event)">
        <ion-refresher-content></ion-refresher-content>
      </ion-refresher>

      <!-- Loading -->
      <div class="ion-text-center ion-padding" v-if="loading">
        <ion-spinner color="primary"></ion-spinner>
      </div>

      <!-- List -->
      <div
        class="ion-padding-horizontal"
        v-for="coin in displayedCoins"
        :key="coin.id"
        style="border-bottom: 1px solid #e0e0e0"
      >
        <ion-row class="ion-justify-content-between ion-align-items-center">
          <ion-col>
            <p>Rank</p>
            <h2>{{ coin.rank }}</h2>
          </ion-col>
          <ion-col>
            <p>{{ coin.name }}</p>
            <h2>{{ coin.symbol }}</h2>
          </ion-col>
          <ion-col>
            <p>USD</p>
            <h2>{{ coin.price_usd }}</h2>
          </ion-col>
        </ion-row>
      </div>

      <!-- Pagination -->
      <ion-row
        class="ion-justify-content-center ion-pading ion-align-items-center"
      >
        <ion-button :disabled="page <= 1" @click="page--">Previous</ion-button>
        <p class="ion-padding-horizontal">Page {{ page }} / {{ totalPages }}</p>
        <ion-button :disabled="page >= totalPages" @click="page++"
          >Next</ion-button
        >
      </ion-row>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonButtons,
  IonButton,
  IonSpinner,
  IonRow,
  IonCol,
  IonRefresher,
  IonRefresherContent,
} from "@ionic/vue";
import { ref, onMounted, computed } from "vue";

const coins = ref<any[]>([]);
const loading = ref(true);
const page = ref(1);
const perPage = 10;

const displayedCoins = computed(() => {
  const start = (page.value - 1) * perPage;
  const end = start + perPage;

  return coins.value.slice(start, end);
});

const totalPages = computed(() => Math.ceil(coins.value.length / perPage));

const fetchData = async () => {
  loading.value = true;

  const res = await fetch("https://api.coinlore.net/api/tickers/");
  const json = await res.json();

  coins.value = json.data;
  page.value = 1;
  loading.value = false;
};

const refreshData = () => {
  fetchData();
};

const handleRefresh = (event: any) => {
  fetchData().then(() => {
    event.target.complete();
  });
};

onMounted(() => {
  fetchData();
});
</script>

<style scoped></style>
