<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i2zddut4y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="i2zddut4y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:chocolatey" {...props}></Icon>
