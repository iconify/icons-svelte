<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z4y1bbc0i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="z4y1bbc0i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:espressif" {...props}></Icon>
