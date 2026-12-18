<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tihtm2b9f.css';
import '../../css/z/z84t954fi.css';
import '../../css/c/cc5mvf06b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tihtm2b9f"/><path class="z84t954fi"/><line x1="9.5" x2="12.5" y1="9.5" y2="9.5"/><path class="cc5mvf06b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:piggy-bank-minus" {...props}></Icon>
