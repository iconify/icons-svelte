<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i9x0fcifb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="i9x0fcifb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:printbench-dark" {...props}></Icon>
