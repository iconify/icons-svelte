<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i46glybkh.css';
import '../../css/l/l4j6fw-jn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i46glybkh"/><line x1="8.5" x2="15.5" y1="8" y2="8"/><path class="l4j6fw-jn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:receipt-download" {...props}></Icon>
