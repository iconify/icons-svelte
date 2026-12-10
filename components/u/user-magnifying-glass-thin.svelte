<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d06h6gbai.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="d06h6gbai"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-magnifying-glass-thin" {...props}></Icon>
