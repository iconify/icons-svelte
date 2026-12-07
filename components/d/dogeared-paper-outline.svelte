<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ty5u2eb3g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ty5u2eb3g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:dogeared-paper-outline" {...props}></Icon>
