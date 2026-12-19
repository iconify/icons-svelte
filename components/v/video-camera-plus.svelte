<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vw289p62f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vw289p62f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:video-camera-plus" {...props}></Icon>
