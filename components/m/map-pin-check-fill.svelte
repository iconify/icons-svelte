<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ewot35l-g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ewot35l-g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-check-fill" {...props}></Icon>
