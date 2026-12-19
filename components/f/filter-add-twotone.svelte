<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/v/vn2v1qwvq.css';
import '../../css/q/qbnlo887d.css';
import '../../css/i/i3do4-bhm.css';
import '../../css/h/hkgdy5znz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="vn2v1qwvq"/><path class="qbnlo887d"/><path class="i3do4-bhm"/><path class="hkgdy5znz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:filter-add-twotone" {...props}></Icon>
