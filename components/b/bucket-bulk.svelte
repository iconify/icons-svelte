<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/wu3e2zbqi.css';
import '../../css/u/uhrv22bwh.css';
import '../../css/v/v026g4akn.css';
import '../../css/x/xhptb9j2g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wu3e2zbqi"/><path class="uhrv22bwh"/><path class="v026g4akn"/><path class="xhptb9j2g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bucket-bulk" {...props}></Icon>
