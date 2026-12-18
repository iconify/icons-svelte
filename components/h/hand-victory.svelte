<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/t03cippdm.css';
import '../../css/l/lu1s54bpq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t03cippdm"/><line x1="17.75" x2="17.75" y1="11.5" y2="13.5"/><path class="lu1s54bpq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hand-victory" {...props}></Icon>
