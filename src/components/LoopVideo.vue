<script setup lang="ts">
// A muted, looping clip of a real session. It loads only when it scrolls into view,
// and people who ask for reduced motion see the still poster frame instead.
import { onBeforeUnmount, onMounted, ref } from "vue";

const props = defineProps<{
  name: string; // files in public/media/loops: <name>.webm, <name>.mp4, <name>.jpg
  alt: string;
  width?: number;
  height?: number;
}>();

const base = import.meta.env.BASE_URL;
const src = (ext: string) => `${base}media/loops/${props.name}.${ext}`;
const el = ref<HTMLVideoElement | null>(null);
const reduced = ref(false);
let observer: IntersectionObserver | null = null;

onMounted(() => {
  reduced.value = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  const v = el.value;
  if (!v || reduced.value) return;
  observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) {
        if (v.preload !== "auto") { v.preload = "auto"; v.load(); }
        v.play().catch(() => {});
      } else {
        v.pause();
      }
    },
    { rootMargin: "200px" },
  );
  observer.observe(v);
});
onBeforeUnmount(() => observer?.disconnect());
</script>

<template>
  <img
    v-if="reduced"
    :src="src('jpg')"
    :alt="alt"
    :width="width ?? 1280"
    :height="height ?? 720"
    class="block h-auto w-full"
    loading="lazy"
  />
  <video
    v-else
    ref="el"
    :poster="src('jpg')"
    :aria-label="alt"
    :width="width ?? 1280"
    :height="height ?? 720"
    class="block h-auto w-full"
    muted
    loop
    playsinline
    preload="none"
  >
    <source :src="src('webm')" type="video/webm" />
    <source :src="src('mp4')" type="video/mp4" />
  </video>
</template>
