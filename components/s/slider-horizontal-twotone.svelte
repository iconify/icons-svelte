<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yl4lbgjwr.css';
import '../../css/h/hyuj1bbex.css';
import '../../css/s/se5v57wwf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yl4lbgjwr"/><path class="hyuj1bbex"/><path class="se5v57wwf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-horizontal-twotone" {...props}></Icon>
