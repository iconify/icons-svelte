<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tdp9qybnq.css';
import '../../css/e/e48vk-gnp.css';
import '../../css/g/g-kmxqb-l.css';
import '../../css/h/h-z8tqb8d.css';
import '../../css/i/i_o-jpbsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tdp9qybnq"/><path class="e48vk-gnp"/><path class="g-kmxqb-l"/><path class="h-z8tqb8d"/><path class="i_o-jpbsy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:map-pin-check-filled" {...props}></Icon>
