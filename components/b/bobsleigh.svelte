<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wte_7obdz.css';
import '../../css/t/t8bljsbwx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wte_7obdz"/><line x1="4" x2="19" y1="18.5" y2="18.5"/><path class="t8bljsbwx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bobsleigh" {...props}></Icon>
