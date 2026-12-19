<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ekh-mf05e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ekh-mf05e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:leaflet" {...props}></Icon>
