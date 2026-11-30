<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zgago0byv.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/ng8n6ybcr.css';
import '../../css/y/ygbs7gbiy.css';
import '../../css/o/o4s0i-bov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary zgago0byv"/><g class="dt0cm9dhy primary"><path class="ng8n6ybcr"/><path class="ygbs7gbiy"/><path class="o4s0i-bov"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:history-pause-duo" {...props}></Icon>
