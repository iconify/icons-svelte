<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vbu4l6b7i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vbu4l6b7i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eraser-logo" {...props}></Icon>
