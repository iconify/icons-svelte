<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wlvdu8-bv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wlvdu8-bv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bluetooth-twotone" {...props}></Icon>
