<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/kwpyttb9p.css';
import '../../css/w/wdl-ttwhv.css';
import '../../css/j/j7t6z5g5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kwpyttb9p"/><path class="wdl-ttwhv"/><path class="j7t6z5g5h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-like-outline" {...props}></Icon>
