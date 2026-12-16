<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="nn9gv5bui"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:square-play-sharp-fill" {...props}></Icon>
<style>
:global(.nn9gv5bui) {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M3 2L21 2C21.5523 2 22 2.4477 22 3L22 21C22 21.5523 21.5523 22 21 22L3 22C2.4477 22 2 21.5523 2 21L2 3C2 2.4477 2.4477 2 3 2ZM8.771 6.4533L16.289 11.152C16.9157 11.5437 16.9157 12.4563 16.289 12.848L8.771 17.5467C8.1049 17.963 7.241 17.4841 7.241 16.6987L7.241 7.3013C7.241 6.5159 8.1049 6.037 8.771 6.4533Z");
}

</style>
