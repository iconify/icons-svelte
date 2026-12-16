<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ozx1eubee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ozx1eubee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sad-face-with-tear-in-circle" {...props}></Icon>
