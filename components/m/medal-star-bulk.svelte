<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h4fwun4_v.css';
import '../../css/d/dxgsu15_a.css';
import '../../css/e/exzgzbbka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h4fwun4_v"/><path class="dxgsu15_a"/><path class="exzgzbbka"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:medal-star-bulk" {...props}></Icon>
