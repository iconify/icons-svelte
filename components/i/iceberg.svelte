<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x-oz-tbsq.css';
import '../../css/r/rkew9t2kq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x-oz-tbsq"/><line x1="2.75" x2="21.25" y1="12" y2="12"/><path class="rkew9t2kq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:iceberg" {...props}></Icon>
