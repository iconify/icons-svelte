<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5k0x6b4h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="y5k0x6b4h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:router-light" {...props}></Icon>
