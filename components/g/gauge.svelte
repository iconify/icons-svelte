<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h-l7nbcvx.css';
import '../../css/n/nxcjk5gco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h-l7nbcvx"/><circle class="nxcjk5gco"/><line x1="13.25" x2="16.5" y1="12.75" y2="9.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gauge" {...props}></Icon>
