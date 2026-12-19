<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tye0eobsx.css';
import '../../css/b/bid96bfzr.css';
import '../../css/a/acouy0-xs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tye0eobsx"/><path class="bid96bfzr"/><path class="acouy0-xs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:music-square-remove-bulk" {...props}></Icon>
