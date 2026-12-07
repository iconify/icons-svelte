<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j3frc-bsc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="j3frc-bsc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:dogeared-paper-with-justified-text" {...props}></Icon>
