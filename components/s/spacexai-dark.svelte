<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rjbkziboi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":2176,"height":831,"left":40};
const content = `<path class="rjbkziboi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:spacexai-dark" {...props}></Icon>
