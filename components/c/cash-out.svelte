<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j1s6_p65p.css';
import '../../css/y/yq39m3bfw.css';
import '../../css/f/fqqqahb5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="j1s6_p65p"/><circle class="yq39m3bfw"/><line x1="16.25" x2="21" y1="7.75" y2="3"/><path class="fqqqahb5r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cash-out" {...props}></Icon>
