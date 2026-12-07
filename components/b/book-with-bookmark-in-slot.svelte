<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x22wdqbjf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="x22wdqbjf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:book-with-bookmark-in-slot" {...props}></Icon>
