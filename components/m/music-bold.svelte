<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zb5bm8byd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zb5bm8byd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:music-bold" {...props}></Icon>
