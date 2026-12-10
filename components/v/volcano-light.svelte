<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vhiakbbca.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="vhiakbbca"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:volcano-light" {...props}></Icon>
