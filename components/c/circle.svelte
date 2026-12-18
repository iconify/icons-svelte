<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ky7e17b2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ky7e17b2d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:circle" {...props}></Icon>
