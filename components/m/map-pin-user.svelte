<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n0j75xbhb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="n0j75xbhb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-user" {...props}></Icon>
