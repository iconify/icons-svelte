<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fz32xyb3a.css';
import '../../css/s/s1_f7dtji.css';
import '../../css/t/t650ie00d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fz32xyb3a"/><line x1="3" x2="17" y1="14" y2="14"/><path class="s1_f7dtji"/><path class="t650ie00d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:world-travel" {...props}></Icon>
