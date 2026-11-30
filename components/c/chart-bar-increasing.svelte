<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vajax-0mf.css';
import '../../css/d/d-kd4zb6l.css';
import '../../css/x/xv_qfablc.css';
import '../../css/k/kyzykiukp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vajax-0mf"/><path class="d-kd4zb6l"/><path class="xv_qfablc"/><path class="kyzykiukp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-bar-increasing" {...props}></Icon>
