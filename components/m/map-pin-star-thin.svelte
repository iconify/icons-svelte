<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/knjqnlb0m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="knjqnlb0m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-star-thin" {...props}></Icon>
