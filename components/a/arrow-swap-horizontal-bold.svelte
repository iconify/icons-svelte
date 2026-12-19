<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yg5sxsbng.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yg5sxsbng"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-swap-horizontal-bold" {...props}></Icon>
