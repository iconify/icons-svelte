<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wb57m1bqa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="wb57m1bqa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-x-light" {...props}></Icon>
