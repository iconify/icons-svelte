<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ukt4-0bwf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ukt4-0bwf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:video-camera-dot" {...props}></Icon>
