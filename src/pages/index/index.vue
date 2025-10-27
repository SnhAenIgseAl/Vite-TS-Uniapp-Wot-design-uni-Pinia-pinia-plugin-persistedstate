<template>
  <view class="content">
    <wd-button>按钮</wd-button>
  </view>
</template>

<script setup lang="ts">
import { useTabStore } from "@/stores";

let tabStore = useTabStore()

console.log(tabStore.tabIndex);

</script>

<style>

</style>
