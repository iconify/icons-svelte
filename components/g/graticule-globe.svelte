<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e4u33-k7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="e4u33-k7r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:graticule-globe" {...props}></Icon>
