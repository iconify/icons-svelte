<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j5qdj_brr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="j5qdj_brr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:leaflet-wordmark" {...props}></Icon>
