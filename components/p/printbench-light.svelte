<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dq9xroo-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="dq9xroo-t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:printbench-light" {...props}></Icon>
