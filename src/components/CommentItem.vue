<script setup lang="ts">
const props = defineProps({
  authorName: String,
  commentText: String,
});
</script>

<template>
  <div class="commentList">
    <p id="authorName">{{ authorName }}</p>
    <p id="commentText">{{ commentText }}</p>
  </div>
</template>

<style scoped>
.commentList {
  border: dotted thin #949593;
  margin: 0 0 10px 0;
}

#authorName {
  font-style: oblique;
  text-decoration: underline;
}

#commentText {
  font-size: 20px;
}
</style>
