<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rd25vo9rl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="rd25vo9rl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-europe-light" {...props}></Icon>
