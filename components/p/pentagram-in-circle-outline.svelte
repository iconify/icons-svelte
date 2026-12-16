<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ktng84buq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ktng84buq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pentagram-in-circle-outline" {...props}></Icon>
