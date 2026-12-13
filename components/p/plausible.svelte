<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dx44yc1rl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="dx44yc1rl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:plausible" {...props}></Icon>
