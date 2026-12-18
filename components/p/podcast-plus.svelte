<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yvz9c8brq.css';
import '../../css/d/dueoc2baa.css';
import '../../css/d/du5ivbcjw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="yvz9c8brq"/><path class="dueoc2baa"/><path class="du5ivbcjw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:podcast-plus" {...props}></Icon>
