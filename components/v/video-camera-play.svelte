<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/luy8bac5e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="luy8bac5e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:video-camera-play" {...props}></Icon>
