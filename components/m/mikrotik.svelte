<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sxhv6ibpa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="sxhv6ibpa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:mikrotik" {...props}></Icon>
