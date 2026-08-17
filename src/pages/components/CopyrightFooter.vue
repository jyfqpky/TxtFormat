<script setup lang="ts">
// v0.1.6
import {NButton, NSpace, NIcon} from "naive-ui";

// region - Long text html
const githubIconHtml = `<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 512 512"><path d="M256 32C132.3 32 32 134.9 32 261.7c0 101.5 64.2 187.5 153.2 217.9a17.56 17.56 0 0 0 3.8.4c8.3 0 11.5-6.1 11.5-11.4c0-5.5-.2-19.9-.3-39.1a102.4 102.4 0 0 1-22.6 2.7c-43.1 0-52.9-33.5-52.9-33.5c-10.2-26.5-24.9-33.6-24.9-33.6c-19.5-13.7-.1-14.1 1.4-14.1h.1c22.5 2 34.3 23.8 34.3 23.8c11.2 19.6 26.2 25.1 39.6 25.1a63 63 0 0 0 25.6-6c2-14.8 7.8-24.9 14.2-30.7c-49.7-5.8-102-25.5-102-113.5c0-25.1 8.7-45.6 23-61.6c-2.3-5.8-10-29.2 2.2-60.8a18.64 18.64 0 0 1 5-.5c8.1 0 26.4 3.1 56.6 24.1a208.21 208.21 0 0 1 112.2 0c30.2-21 48.5-24.1 56.6-24.1a18.64 18.64 0 0 1 5 .5c12.2 31.6 4.5 55 2.2 60.8c14.3 16.1 23 36.6 23 61.6c0 88.2-52.4 107.6-102.3 113.3c8 7.1 15.2 21.1 15.2 42.5c0 30.7-.3 55.5-.3 63c0 5.4 3.1 11.5 11.4 11.5a19.35 19.35 0 0 0 4-.4C415.9 449.2 480 363.1 480 261.7C480 134.9 379.7 32 256 32z" fill="currentColor"></path></svg>`;

withDefaults(
    defineProps<{
      author?: string,
      projectUrl?: string,
      license?: string,
      version?: string,
      addition?: string,
      repoButtonText?: string,
    }>(),
    {
      author: "GitHub@laorange",
      license: "AGPL-3.0 License",
      repoButtonText: "查看源代码",
    },
);
// endregion

const year = (new Date()).getFullYear();

function goTo(url: string) {
  window.open(url);
}
</script>

<template>
  <div class="copyright-div">
    <div class="copyright-div-content">
      <n-space class="copyright-text-content" :size="10" :vertical="true" justify="center" align="center">
        <n-space :size="30">
          <n-button type="info" dashed size="tiny" v-if="projectUrl" @click="goTo(projectUrl ?? '')">
            {{ repoButtonText }}
            <template #icon>
              <n-icon v-html="githubIconHtml"/>
            </template>
          </n-button>
        </n-space>
        <n-space :size="5" :vertical="true" justify="center" align="center">
          <slot/>
          <div v-if="addition">{{ addition }}</div>
          <div>
            <span v-if="version">v{{ version }}</span>
            <span v-if="!!version && !!license">丨</span>
            <span v-if="license">Released under {{ license }}</span></div>
          <div v-if="author">Copyright © {{ year }} {{ author }}</div>
        </n-space>
      </n-space>
    </div>
  </div>
</template>

<style scoped>
.copyright-div {
  font-size: 12px;
  margin: 30px 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  align-content: space-between;
}

a:link, a:visited {
  text-decoration: none;
  color: black;
  cursor: pointer;
}

a:hover {
  color: #00af50;
}
</style>
