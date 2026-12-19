<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tsl872qbb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tsl872qbb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:line-arrow-right-bold" {...props}></Icon>
