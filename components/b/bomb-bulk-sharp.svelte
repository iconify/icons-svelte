<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="anrqylb6v"/><path class="y-irmbcmp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:bomb-bulk-sharp" {...props}></Icon>
<style>
:global(.anrqylb6v) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M17.192 11.223a7.71 7.71 0 1 1-4.415-4.415l1.516-1.515a1 1 0 0 1 1.414 0l3 3a1 1 0 0 1 0 1.414Z");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.y-irmbcmp) {
  d: path("M15.793 6.793L18 4.586V3a1 1 0 0 1 1-1h2a1 1 0 0 1 0 2h-1v1c0 .265-.105.52-.293.707l-2.5 2.5a.999.999 0 1 1-1.414-1.414m-9.478 5.65c.2-.476.491-.908.857-1.271A3.98 3.98 0 0 1 10 10a1 1 0 0 1 0 2c-.533 0-1.039.207-1.414.586A1.98 1.98 0 0 0 8 14a1 1 0 0 1-2 0a4 4 0 0 1 .315-1.557");
}

</style>
