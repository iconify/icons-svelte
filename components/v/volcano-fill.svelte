<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sw56-eb3a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="sw56-eb3a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:volcano-fill" {...props}></Icon>
