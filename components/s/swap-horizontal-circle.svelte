<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/z/zktuh2b4b.css';
import '../../css/l/ler7rlbgb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><line x1="7.5" x2="16.5" y1="9.5" y2="9.5"/><path class="zktuh2b4b"/><line x1="16.5" x2="7.5" y1="14.5" y2="14.5"/><path class="ler7rlbgb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:swap-horizontal-circle" {...props}></Icon>
