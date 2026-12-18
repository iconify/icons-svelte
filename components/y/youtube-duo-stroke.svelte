<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yt-a__5wo.css';
import '../../css/v/v6oy_kb6c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yt-a__5wo"/><path class="v6oy_kb6c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:youtube-duo-stroke" {...props}></Icon>
