<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9o5lqgpd.css';
import '../../css/y/yeynieo-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9o5lqgpd"/><path class="yeynieo-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:minus-duo-stroke" {...props}></Icon>
