<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xkem7lb9p.css';
import '../../css/i/ikqlb4qru.css';
import '../../css/b/b2vc_gbuo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xkem7lb9p"/><path class="ikqlb4qru"/><path class="b2vc_gbuo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:filter-search-outline" {...props}></Icon>
