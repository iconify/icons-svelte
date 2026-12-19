<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/sq8zu8bsw.css';
import '../../css/v/vvt_yr4cw.css';
import '../../css/z/zierkmxwh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sq8zu8bsw"/><path class="vvt_yr4cw"/><path class="zierkmxwh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:notification-outline" {...props}></Icon>
