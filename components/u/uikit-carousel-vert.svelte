<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zh-45bb0r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zh-45bb0r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-carousel-vert" {...props}></Icon>
