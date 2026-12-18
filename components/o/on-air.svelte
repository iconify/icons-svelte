<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wjdxlc6cl.css';
import '../../css/h/hj0tggb9a.css';
import '../../css/d/dcgw77bis.css';
import '../../css/t/ty3s97b8g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wjdxlc6cl"/><path class="hj0tggb9a"/><circle class="dcgw77bis"/><path class="ty3s97b8g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:on-air" {...props}></Icon>
