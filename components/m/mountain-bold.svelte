<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hwlkqacly.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="hwlkqacly"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:mountain-bold" {...props}></Icon>
