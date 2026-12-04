<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nlczudb5x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="nlczudb5x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:zeromq" {...props}></Icon>
