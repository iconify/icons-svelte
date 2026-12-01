<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<path class="jcdku_opv"/><path class="mmmtwuddg"/><path class="eq436ed5y"/><path class="kfaetpt7y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vscode-icons:folder-type-buildkite-opened" {...props}></Icon>
<style>
:global(.eq436ed5y) {
  fill: var(--svg-color--30f2a2, #30f2a2);
  d: path("m5.9 13.9l8 3.92v8l-8-3.92Zm16.08 0l7.92 3.92l-7.92 4.08Z");
}

:global(.jcdku_opv) {
  fill: var(--svg-color--7bdbb6, #7bdbb6);
  d: path("M27.5 5.5h-9.3l-2.1 4.2H4.4v16.8h25.2v-21Zm0 18.7H6.6V11.8h20.8Zm0-14.5h-8.2l1.1-2.1h7.1Z");
}

:global(.kfaetpt7y) {
  fill: var(--svg-color--14cc80, #14cc80);
  d: path("m21.98 13.9l-8.08 3.92v8l8.08-3.92Zm7.92 3.92l-7.92 4.08v8l7.92-4.08Z");
}

:global(.mmmtwuddg) {
  fill: var(--svg-color--7bdbb6, #7bdbb6);
  d: path("M25.7 13.7H.5l3.8 12.8h25.2z");
}

</style>
