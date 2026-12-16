<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w07wvgbry.css';
import '../../css/z/zamxbmubp.css';
import '../../css/z/zq9zv-bdr.css';
import '../../css/e/eckbdzbcr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w07wvgbry"/><path class="zamxbmubp"/><path class="zq9zv-bdr"/><path class="eckbdzbcr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:smartphone-record" {...props}></Icon>
