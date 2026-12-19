<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dc5vknbtb.css';
import '../../css/q/qb5xm4-1x.css';
import '../../css/l/lk6c1cc5t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dc5vknbtb"/><path class="qb5xm4-1x"/><path class="lk6c1cc5t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-2-bulk" {...props}></Icon>
