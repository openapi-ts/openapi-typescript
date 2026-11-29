<script setup>
import DefaultTheme from "vitepress/theme";

import sponsors from "../../data/sponsors.json";

const { Layout } = DefaultTheme;
</script>

<template>
  <Layout>
    <template #layout-top
      ><a
        class="banner"
        href="https://github.com/openapi-ts/openapi-typescript/issues/2874"
      >
        ⚠️ OpenAPI TypeScript is in maintenance mode.
      </a></template
    >

    <!-- Sidebar sponsors -->
    <template #sidebar-nav-after>
      <div class="sidebar-hosting">
        Powered by <a href="https://netlify.com">Netlify</a>
      </div>
    </template>
  </Layout>
</template>

<style scoped>
.banner {
  background-color: var(--vp-c-bg);
  border-bottom: 1px solid var(--vp-c-divider);
  color: var(--vp-c-yellow-1);
  display: flex;
  font-size: var(--banner-font-size);
  font-weight: 500;
  gap: var(--banner-gap);
  height: var(--banner-height);
  line-height: 1;
  justify-content: center;
  text-decoration: underline;
  align-items: center;
  min-height: 1rem;
  padding-left: 1.5rem;
  padding-right: 1.5rem;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;
}

.sidebar-hosting {
  color: var(--vp-c-text-3);
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.0625em;
  margin-block-start: 2rem;
  text-transform: uppercase;

  a {
    color: var(--vp-c-brand-1);
    text-decoration: underline;

    &:hover,
    &:focus-visible {
      color: var(--vp-c-brand-2);
    }
  }
}
</style>

<style>
:root {
  --banner-gap: 1.5rem;
  --banner-height: 2.25rem;
  --banner-font-size: 0.875rem;
  --vp-layout-top-height: var(
    --banner-height
  ); /* Vitepress’ variable that allows for banners */
}

@media (width >= 720px) {
  :root {
    --banner-gap: 2rem;
  }
}

@media (width >= 1200px) {
  :root {
    --banner-gap: 2.5rem;
    --banner-height: 2.5rem;
    --banner-font-size: 1rem;
  }
}

/** tighten up nav a scootch */
.Layout {
  --vp-nav-height: 56px;
}
</style>
