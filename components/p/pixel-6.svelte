<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m1279mqav.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="m1279mqav"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pixel-6" {...props}></Icon>
