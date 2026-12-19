<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tm5699bmv.css';
import '../../css/k/k2jxzsrcr.css';
import '../../css/v/vn6wpofbh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tm5699bmv"/><path class="k2jxzsrcr"/><path class="vn6wpofbh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bubble-bold" {...props}></Icon>
