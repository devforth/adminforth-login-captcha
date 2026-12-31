<template>
  <div class="w-full flex flex-wrap justify-center items-center">
    <div class="w-full" ref="widgetHost"></div>
    <p v-if="loadFailed" role="alert" class="w-full text-sm text-lightInputErrorColor dark:text-darkInputErrorColor">
      {{ $t('The captcha could not be loaded. Check your connection and ad blocker, then reload the page.') }}
    </p>
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, ref, watch } from 'vue';
import { useCoreStore } from '@/stores/core';

const coreStore = useCoreStore();

interface Props {
  meta: {
    renderWidgetFunctionName: string;
    containerId: string;
    siteKey: string;
  };
  /**
   * Incremented by login page on every rejected login attempt.
   */
  failedLoginAttempts?: number;
}

const props = defineProps<Props>();

// the script of the captcha provider can come later than the login page
const LOAD_TIMEOUT_MS = 10_000;

const widgetHost = ref<HTMLElement | null>(null);
const loadFailed = ref(false);
let loadCheck: ReturnType<typeof setInterval> | undefined;
const emit = defineEmits<{
  (event: 'update:disableLoginButton', value: boolean): void;
  (event: 'update:setLoginParam', name: string, value: string | undefined): void;
}>();
const theme = coreStore.theme;

onMounted(() => {
  renderWidget();
});

// solved captcha is spent by a single login attempt, so after rejected attempt user has to solve a new one
watch(() => props.failedLoginAttempts, () => {
  renderWidget();
});

onUnmounted(() => clearInterval(loadCheck));

function renderWidget() {
  const fnName = props.meta.renderWidgetFunctionName;
  const renderFn = (window as any)[fnName];
  if (typeof renderFn !== 'function') {
    console.warn(`Function ${fnName} not found on window`);
    return;
  }

  // captcha providers refuse to render into element which already holds a widget, so every render
  // gets a brand new container element
  widgetHost.value.innerHTML = '';
  const container = document.createElement('div');
  container.id = props.meta.containerId;
  container.className = 'w-full';
  container.dataset.theme = theme;
  widgetHost.value.appendChild(container);

  setToken(undefined);

  clearInterval(loadCheck);
  const startedAt = Date.now();
  loadCheck = setInterval(() => {
    const loaded = container.hasChildNodes();
    loadFailed.value = !loaded && Date.now() - startedAt > LOAD_TIMEOUT_MS;
    if (loaded) {
      clearInterval(loadCheck);
    }
  }, 500);

  // the captcha of a former attempt can still report its expiry, which must not clear the new token
  renderFn(props.meta.containerId, props.meta.siteKey, setToken, () => container.isConnected && setToken(undefined));
}

// token is sent with the /login request, so login is allowed only while there is an unexpired one
function setToken(token: string | undefined) {
  if (token) {
    // an invisible captcha draws nothing and gives only a token
    clearInterval(loadCheck);
    loadFailed.value = false;
  }
  emit('update:setLoginParam', 'captchaToken', token);
  emit('update:disableLoginButton', !token);
}

</script>
