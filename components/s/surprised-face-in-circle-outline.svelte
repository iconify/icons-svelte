<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tvi66ybft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="tvi66ybft"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:surprised-face-in-circle-outline" {...props}></Icon>
