<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x-m6p4lrl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="x-m6p4lrl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:book-with-map-pin-with-dot" {...props}></Icon>
