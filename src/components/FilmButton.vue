<script setup lang="ts">
// "Watch Chatty in 60 seconds": a small play link that opens the film in a dialog over the page.
// The video loads only when the dialog opens, starts with sound (the click allows it), and stops on close.
import { ref } from "vue";
import { DialogClose, DialogContent, DialogOverlay, DialogPortal, DialogRoot, DialogTitle, DialogTrigger } from "radix-vue";
import { Play, X } from "lucide-vue-next";

const base = import.meta.env.BASE_URL;
const src = (ext: string) => `${base}media/film/chatty-in-60-seconds.${ext}`;
const open = ref(false);
</script>

<template>
  <DialogRoot v-model:open="open">
    <DialogTrigger
      class="group inline-flex items-center gap-3 rounded-full py-1 pr-3 text-sm font-medium text-foreground/80 transition-colors hover:text-foreground"
    >
      <span
        class="flex size-9 items-center justify-center rounded-full bg-primary text-primary-foreground shadow-lg shadow-primary/30 transition-transform group-hover:scale-110"
      >
        <Play class="ml-0.5 size-4 fill-current" />
      </span>
      Watch Chatty in 60 seconds
    </DialogTrigger>
    <DialogPortal>
      <DialogOverlay class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm" />
      <DialogContent
        class="fixed left-1/2 top-1/2 z-50 w-[min(92vw,1100px)] -translate-x-1/2 -translate-y-1/2 outline-none"
        :aria-describedby="undefined"
      >
        <DialogTitle class="sr-only">Chatty in 60 seconds</DialogTitle>
        <div class="overflow-hidden rounded-2xl border border-white/10 bg-black shadow-2xl">
          <video
            v-if="open"
            class="block aspect-video w-full"
            :poster="src('jpg')"
            controls
            autoplay
            playsinline
            preload="auto"
          >
            <source :src="src('webm')" type="video/webm" />
            <source :src="src('mp4')" type="video/mp4" />
          </video>
        </div>
        <DialogClose
          class="absolute -top-11 right-0 flex size-9 items-center justify-center rounded-full bg-white/10 text-white transition-colors hover:bg-white/20"
          aria-label="Close the video"
        >
          <X class="size-5" />
        </DialogClose>
      </DialogContent>
    </DialogPortal>
  </DialogRoot>
</template>
