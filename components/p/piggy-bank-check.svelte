<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tihtm2b9f.css';
import '../../css/z/z84t954fi.css';
import '../../css/p/pzp-oacop.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tihtm2b9f"/><path class="z84t954fi"/><line x1="9.5" x2="12.5" y1="9.5" y2="9.5"/><path class="pzp-oacop"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:piggy-bank-check" {...props}></Icon>
