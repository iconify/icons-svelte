<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a2i29tl_i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="a2i29tl_i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:nauseous-face-in-circle-outline" {...props}></Icon>
