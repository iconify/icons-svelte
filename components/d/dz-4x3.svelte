<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/x/xbzc92bph.css';
import '../../css/h/htn4j8b4r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="xbzc92bph"/><path class="htn4j8b4r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:dz-4x3" {...props}></Icon>
