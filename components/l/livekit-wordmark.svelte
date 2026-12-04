<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n65-06b7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="n65-06b7r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:livekit-wordmark" {...props}></Icon>
