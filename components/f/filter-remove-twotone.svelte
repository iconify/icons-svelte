<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/v/vn2v1qwvq.css';
import '../../css/c/ckxr2jugk.css';
import '../../css/c/cu8p8wp_r.css';
import '../../css/h/hkgdy5znz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="vn2v1qwvq"/><path class="ckxr2jugk"/><path class="cu8p8wp_r"/><path class="hkgdy5znz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:filter-remove-twotone" {...props}></Icon>
