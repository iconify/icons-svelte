<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rl4w37lpv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="rl4w37lpv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pentagram-in-circle" {...props}></Icon>
