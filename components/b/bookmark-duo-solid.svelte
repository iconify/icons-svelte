<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yagu33wzs.css';
import '../../css/y/yux0lrhmy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yagu33wzs"/><path class="yux0lrhmy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bookmark-duo-solid" {...props}></Icon>
