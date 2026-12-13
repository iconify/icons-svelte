<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s7wtx0w4r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="s7wtx0w4r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:xarray" {...props}></Icon>
