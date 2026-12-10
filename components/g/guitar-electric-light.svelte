<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mijf96wbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="mijf96wbd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:guitar-electric-light" {...props}></Icon>
