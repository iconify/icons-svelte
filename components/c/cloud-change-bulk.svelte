<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hshlzvbpv.css';
import '../../css/f/f77woibzh.css';
import '../../css/m/m78xlbblh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hshlzvbpv"/><path class="f77woibzh"/><path class="m78xlbblh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-change-bulk" {...props}></Icon>
