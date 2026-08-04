<script setup lang="ts">
import { ref } from "vue";
import CounterButton from "./components/CounterButton.vue";
import CommentItem from "./components/CommentItem.vue";

const count = ref(0);

const increment = () => {
  count.value = count.value + 1;
};

const reset = () => {
  count.value = 0;
};

const comments = ref([
  { id: 1, author: "Alice", text: "素晴らしい記事です！" },
  { id: 2, author: "Bob", text: "面白かったです！！！" },
  { id: 3, author: "Noah", text: "楽しく読ませていただきました。" },
  { id: 4, author: "Alice", text: "ためになる！" },
  { id: 5, author: "Bob", text: "興味深い。" },
]);
</script>

<template>
  <div class="counterContainer">
    <p class="p-big">カウンターアプリ</p>
    <span>
      <CounterButton @click="increment">ここを押す</CounterButton>
    </span>
    <CounterButton @click="reset">リセット</CounterButton>
    <p>現在の数字: {{ count }}</p>
    <p id="achievement" v-if="count % 10 === 0 && count > 0">
      {{ count }} 回クリック達成！
    </p>
  </div>

  <div class="commentListContainer">
    <p class="p-big">コメントリスト</p>
    <CommentItem
      v-for="comment in comments"
      :key="comment.id"
      :authorName="comment.author"
      :commentText="comment.text"
    />
  </div>
</template>

<style scoped>
.p-big {
  font-size: 24px;
}

.counterContainer {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

#achievement {
  font-size: 20px;
  color: red;
}
</style>
