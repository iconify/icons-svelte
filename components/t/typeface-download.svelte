<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/ry14yfbmt.css';
import '../../css/w/w169wwp-q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ry14yfbmt"/><line x1="4.2" x2="10.8" y1="15" y2="15"/><path class="w169wwp-q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:typeface-download" {...props}></Icon>
