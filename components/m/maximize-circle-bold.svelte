<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/x4p9z4pfm.css';
import '../../css/z/zsbkriltv.css';
import '../../css/k/k0r2azckq.css';
import '../../css/z/zzj8onl-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="x4p9z4pfm"/><path class="zsbkriltv"/><path class="k0r2azckq"/><path class="zzj8onl-d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:maximize-circle-bold" {...props}></Icon>
