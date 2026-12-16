<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/ws4_b72zg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ws4_b72zg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:happy-face-with-face-mask-in-circle" {...props}></Icon>
