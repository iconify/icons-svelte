<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ho6pxhior.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ho6pxhior"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:trash-arrow-counter-clockwise-thin" {...props}></Icon>
