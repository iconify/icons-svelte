<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/g/gnxxtsbba.css';
import '../../css/h/hfu_veb1g.css';
import '../../css/x/xb4e38bnt.css';
import '../../css/t/t7ih5vt9o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="gnxxtsbba"/><path class="hfu_veb1g"/><path class="xb4e38bnt"/><path class="t7ih5vt9o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ethereum-eth" {...props}></Icon>
