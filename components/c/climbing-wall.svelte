<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pg5nzgxkb.css';
import '../../css/i/i1s4-zreh.css';
import '../../css/m/m4_lpntjr.css';
import '../../css/k/ke29kbczg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="pg5nzgxkb"/><path class="i1s4-zreh"/><circle class="m4_lpntjr"/><path class="ke29kbczg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:climbing-wall" {...props}></Icon>
