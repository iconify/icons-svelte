<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h4wp4kbia.css';
import '../../css/s/s8yrwrbjw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h4wp4kbia"/><line x1="9.5" x2="20.5" y1="12" y2="12"/><path class="s8yrwrbjw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:log-out" {...props}></Icon>
