<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gt7-f9bfx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="gt7-f9bfx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:route-light" {...props}></Icon>
