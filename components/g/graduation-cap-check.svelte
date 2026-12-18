<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/asa1f73zr.css';
import '../../css/h/hgmq58j-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="asa1f73zr"/><line x1="5" x2="5" y1="9.5" y2="14.5"/><path class="hgmq58j-w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:graduation-cap-check" {...props}></Icon>
