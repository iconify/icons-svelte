<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yqa9oebpr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yqa9oebpr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-refresh" {...props}></Icon>
