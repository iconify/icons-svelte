<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yt6rwybhj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yt6rwybhj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:buildings-2" {...props}></Icon>
