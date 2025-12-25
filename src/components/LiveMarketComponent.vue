<script setup>
import { ref, computed } from "vue";
import { useCoinsStore } from "../store/coinsStore";

const coinStore = useCoinsStore();

const sortMode = ref("none");

const setSortChange = () => {
  sortMode.value = sortMode.value === "change" ? "none" : "change";
};

const setSortVolume = () => {
  sortMode.value = sortMode.value === "volume" ? "none" : "volume";
};

const sortedCoins = computed(() => {
  const data = Array.isArray(coinStore.coinDataTop50)
    ? [...coinStore.coinDataTop50]
    : [];

  if (sortMode.value === "change") {
    return data.sort(
      (a, b) => Number(b.changePercent24Hr) - Number(a.changePercent24Hr)
    );
  }

  if (sortMode.value === "volume") {
    return data.sort((a, b) => Number(b.volumeUsd24Hr) - Number(a.volumeUsd24Hr));
  }

  return data;
});
</script>

<template>
  <div class="bg-[#1B2028] w-full rounded-[10px] p-[20px] mt-[20px] mb-[15px] mx-auto max-w-7xl">
    <div class="flex items-center gap-8">
      <h1 class="text-white font-bold text-3xl">Live Market</h1>
      <div class="text-white">
        <button
          @click="setSortChange"
          :class="
            sortMode === 'change'
              ? 'bg-logoBlue px-8 py-3 rounded-2xl mr-2'
              : 'bg-lightGray px-8 py-3 rounded-2xl mr-2'
          "
        >
          Sort By Change %
        </button>
        <button
          @click="setSortVolume"
          :class="
            sortMode === 'volume'
              ? 'bg-logoBlue px-8 py-3 rounded-2xl'
              : 'bg-lightGray px-8 py-3 rounded-2xl'
          "
        >
          Sort By Volume 24h
        </button>
      </div>
    </div>

    <div class="grid grid-cols-5 gap-4 mt-[20px] text-gray-400">
      <p>Coin</p>
      <p>Change</p>
      <p>Market Cap</p>
      <p>24h Volume</p>
      <p>Price</p>
    </div>

    <div class="max-h-[400px] overflow-y-scroll">
      <div
        v-for="coin in sortedCoins"
        :key="coin.id || coin.symbol || coin.name"
        class="grid grid-cols-5 gap-4 mt-[20px] text-gray-300"
      >
        <p>{{ coin.name }}</p>
        <p
          :class="
            coin.changePercent24Hr < 0
              ? 'font-bold text-red-500'
              : 'font-bold text-[#1ECB4F]'
          "
        >
          {{ Number(coin.changePercent24Hr).toFixed(2) }}%
        </p>
        <p>${{ Number(coin.marketCapUsd).toFixed(0) }}M</p>
        <p>${{ Number(coin.volumeUsd24Hr).toFixed(0) }}M</p>
        <p>${{ Number(coin.priceUsd).toFixed(4) }}</p>
      </div>
    </div>

    <div></div>
  </div>
</template>
