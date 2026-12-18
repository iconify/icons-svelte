<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dojni1e9r.css';
import '../../css/g/gkzx6vbvh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dojni1e9r"/><line x1="2.5" x2="21.5" y1="8" y2="8"/><path class="gkzx6vbvh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:content-filter" {...props}></Icon>
