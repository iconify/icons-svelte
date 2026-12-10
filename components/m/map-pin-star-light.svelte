<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yx8dw4-lz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="yx8dw4-lz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-star-light" {...props}></Icon>
