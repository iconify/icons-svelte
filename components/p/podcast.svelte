<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yvz9c8brq.css';
import '../../css/d/dwwu2gbvz.css';
import '../../css/u/u6h9loi4k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="yvz9c8brq"/><path class="dwwu2gbvz"/><path class="u6h9loi4k"/><line x1="12" x2="12" y1="15.5" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:podcast" {...props}></Icon>
