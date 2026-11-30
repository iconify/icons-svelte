<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jgrcbubuf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="jgrcbubuf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:glider-circles" {...props}></Icon>
