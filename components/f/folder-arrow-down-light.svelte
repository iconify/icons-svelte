<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vqoax9bpp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="vqoax9bpp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-arrow-down-light" {...props}></Icon>
