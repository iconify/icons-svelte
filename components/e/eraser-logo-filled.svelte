<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cfwkqfbhh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cfwkqfbhh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eraser-logo-filled" {...props}></Icon>
