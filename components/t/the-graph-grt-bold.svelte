<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z2yv3acnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z2yv3acnl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:the-graph-grt-bold" {...props}></Icon>
