<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fw5gdlb_g.css';
import '../../css/w/wc31u6q3e.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/y/yzvkhlnms.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fw5gdlb_g"/><path class="wc31u6q3e"/><path class="qkllh3m2d"/><path class="yzvkhlnms"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:code-2-twotone" {...props}></Icon>
