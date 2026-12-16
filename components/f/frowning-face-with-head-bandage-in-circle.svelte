<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k32biibmx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="k32biibmx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:frowning-face-with-head-bandage-in-circle" {...props}></Icon>
