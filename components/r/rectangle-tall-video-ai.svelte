<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ze_y7crlf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ze_y7crlf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-tall-video-ai" {...props}></Icon>
