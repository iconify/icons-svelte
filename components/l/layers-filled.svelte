<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d8i25gbub.css';
import '../../css/d/dj13v5b8d.css';
import '../../css/r/ri499z-mz.css';
import '../../css/x/xkdwwkbtt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d8i25gbub"/><path class="dj13v5b8d"/><path class="ri499z-mz"/><path class="xkdwwkbtt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:layers-filled" {...props}></Icon>
