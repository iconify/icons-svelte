<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o8qrcmbna.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o8qrcmbna"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:scissor-video-audio-image-bold" {...props}></Icon>
