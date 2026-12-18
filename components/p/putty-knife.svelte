<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e0shcrbpl.css';
import '../../css/i/i8w_36mjc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="e0shcrbpl"/><path class="i8w_36mjc"/><line x1="12" x2="12" y1="5.5" y2="8.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:putty-knife" {...props}></Icon>
