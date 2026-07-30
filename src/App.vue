<script setup>
import { computed, ref } from "vue";

const count = ref(0);

const increment = () => {
  count.value = count.value + 1;
};

const incrementFivefold = () => {
  count.value = count.value + 5;
};

const reset = () => {
  count.value = 0;
};

const priceText = ref("");
const quantityText = ref("");

const taxExcluded = computed(() => {
  const result = priceText.value * quantityText.value;
  return result.toFixed(2);
});

const taxIncluded = computed(() => {
  const result = taxExcluded.value * 1.1;
  return result.toFixed(2);
});

const clear = () => {
  priceText.value = "";
  quantityText.value = "";
};
</script>

<template>
  <div class="counterContainer">
    <p class="p-big">カウンターアプリ</p>
    <span>
      <button @click="increment">ここを押す（×1）</button>
      <button @click="incrementFivefold">ここを押す（×5）</button>
    </span>
    <button @click="reset">リセット</button>
    <p>現在の数字: {{ count }}</p>
    <p id="achievement" v-if="count % 10 === 0 && count > 0">
      {{ count }} 回クリック達成！
    </p>
  </div>

  <div class="culculateContainer">
    <p class="p-big">合計専用計算機</p>
    <p>価格: {{ priceText }} 円</p>
    <input type="number" v-model="priceText" placeholder="価格を入力" min="1" />

    <p>数量: {{ quantityText }} 個</p>
    <input
      type="number"
      v-model="quantityText"
      placeholder="数量を入力"
      min="1"
    />
    <button @click="clear">クリア</button>
    <div v-if="priceText !== '' && quantityText !== ''">
      <p id="taxExcluded">税抜:{{ taxExcluded }}円</p>
      <p id="taxIncluded">税込:{{ taxIncluded }}円</p>
    </div>
  </div>
</template>

<style scoped>
.counterContainer {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.p-big {
  font-size: 24px;
}

#achievement {
  font-size: 20px;
  color: red;
}
</style>

<style scoped>
.culculateContainer {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  width: fit-content;
  gap: 10px;
  margin: auto;
}

#taxExcluded {
  font-weight: lighter;
  color: blue;
}
#taxIncluded {
  font-weight: bold;
  color: red;
}
</style>
