<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wfur85a4z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wfur85a4z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:audio-to-image-solid" {...props}></Icon>
