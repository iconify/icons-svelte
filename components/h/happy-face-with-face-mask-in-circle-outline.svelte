<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/an5192bbt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="an5192bbt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:happy-face-with-face-mask-in-circle-outline" {...props}></Icon>
