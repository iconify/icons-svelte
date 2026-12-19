<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/o/og7b3lb1j.css';
import '../../css/r/rtehg9b0m.css';
import '../../css/m/m2--cwbwo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="og7b3lb1j"/><path class="rtehg9b0m"/><path class="m2--cwbwo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:scanner-twotone" {...props}></Icon>
