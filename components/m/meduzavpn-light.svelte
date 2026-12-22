<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v0_9zi46h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="v0_9zi46h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:meduzavpn-light" {...props}></Icon>
