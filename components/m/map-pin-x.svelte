<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cr5yk9bsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="cr5yk9bsh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-x" {...props}></Icon>
