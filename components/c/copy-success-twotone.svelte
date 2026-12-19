<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jv2fahbfp.css';
import '../../css/d/dpgjqcbcr.css';
import '../../css/t/twtcwdbwm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jv2fahbfp"/><path class="dpgjqcbcr"/><path class="twtcwdbwm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:copy-success-twotone" {...props}></Icon>
