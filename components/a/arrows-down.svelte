<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bqx_kveco.css';
import '../../css/h/hkf58vx9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="7" x2="7" y1="4" y2="20"/><path class="bqx_kveco"/><line x1="17" x2="17" y1="4" y2="20"/><path class="hkf58vx9p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrows-down" {...props}></Icon>
