<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yzhxbyxrb.css';
import '../../css/m/m4slbqlxr.css';
import '../../css/e/eezhpityo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yzhxbyxrb"/><path class="m4slbqlxr"/><path class="eezhpityo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-horizontal-bold" {...props}></Icon>
