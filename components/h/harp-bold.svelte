<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rii6_wb5x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="rii6_wb5x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:harp-bold" {...props}></Icon>
