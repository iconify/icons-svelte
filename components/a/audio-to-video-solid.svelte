<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z6jb7d--e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z6jb7d--e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:audio-to-video-solid" {...props}></Icon>
