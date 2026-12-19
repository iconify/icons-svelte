<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/ps5q7eb4l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ps5q7eb4l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-plus" {...props}></Icon>
