<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/shyr5wb-r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="shyr5wb-r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:paper-with-justified-text" {...props}></Icon>
