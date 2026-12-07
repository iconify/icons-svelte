<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ik-zfm8vs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ik-zfm8vs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pixel-9" {...props}></Icon>
