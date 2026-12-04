<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i3arp2bct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="i3arp2bct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:lean4-wordmark" {...props}></Icon>
