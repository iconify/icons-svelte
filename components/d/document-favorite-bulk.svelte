<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/a467w8ixf.css';
import '../../css/w/w7yr7nbkq.css';
import '../../css/d/dvyv_nuso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a467w8ixf"/><path class="w7yr7nbkq"/><path class="dvyv_nuso"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-favorite-bulk" {...props}></Icon>
