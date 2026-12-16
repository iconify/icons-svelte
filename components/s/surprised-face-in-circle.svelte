<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iz2da2z4b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="iz2da2z4b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:surprised-face-in-circle" {...props}></Icon>
