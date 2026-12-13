<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wy75d_p6d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="wy75d_p6d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:freebsd" {...props}></Icon>
