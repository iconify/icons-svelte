<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rj-v7tbuj.css';
import '../../css/n/ndvj2fxjr.css';
import '../../css/e/eovktwpbq.css';
import '../../css/z/zmo17s74k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rj-v7tbuj"/><path class="ndvj2fxjr"/><path class="eovktwpbq"/><path class="zmo17s74k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-heart-filled" {...props}></Icon>
