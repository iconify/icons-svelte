<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gg1ldkbns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="gg1ldkbns"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-star" {...props}></Icon>
