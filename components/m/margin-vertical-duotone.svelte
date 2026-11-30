<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/s/si1p-b0_j.css';
import '../../css/b/bos0j4biy.css';
import '../../css/h/hqu8-q-5e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="si1p-b0_j"/><path class="bos0j4biy"/><path class="hqu8-q-5e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:margin-vertical-duotone" {...props}></Icon>
