<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/x/xj8ctmbnw.css';
import '../../css/m/mav5s0-rh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="xj8ctmbnw"/><path class="mav5s0-rh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ru-4x3" {...props}></Icon>
