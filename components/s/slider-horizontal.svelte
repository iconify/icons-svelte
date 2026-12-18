<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gnz91gbqh.css';
import '../../css/s/sgoiqcq6f.css';
import '../../css/w/wf8-013by.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gnz91gbqh"/><path class="sgoiqcq6f"/><path class="wf8-013by"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:slider-horizontal" {...props}></Icon>
