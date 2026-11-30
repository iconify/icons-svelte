<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vfw6l007e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vfw6l007e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:sign-sagittarius" {...props}></Icon>
