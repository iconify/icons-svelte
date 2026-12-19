<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/v/v54b7ibsq.css';
import '../../css/q/q6synmocd.css';
import '../../css/x/xzb0r6bhc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="v54b7ibsq"/><path class="q6synmocd"/><path class="xzb0r6bhc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:speaker-broken" {...props}></Icon>
