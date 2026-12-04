<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/czy-bma8a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":64.04,"height":83.84};
const content = `<path class="czy-bma8a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:tanstack-light" {...props}></Icon>
