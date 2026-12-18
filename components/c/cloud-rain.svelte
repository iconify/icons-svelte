<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g_0eihbwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g_0eihbwc"/><line x1="8" x2="7" y1="18" y2="21"/><line x1="12" x2="11" y1="18" y2="21"/><line x1="16" x2="15" y1="18" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-rain" {...props}></Icon>
