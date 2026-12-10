<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sokwkk77g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="sokwkk77g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-user-thin" {...props}></Icon>
