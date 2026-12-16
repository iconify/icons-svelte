<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9o9fxtna.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="y9o9fxtna"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:vomiting-face-in-circle-outline" {...props}></Icon>
