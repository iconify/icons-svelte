<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv45f6bor.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":500,"height":94.727};
const content = `<path class="nv45f6bor"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:imax" {...props}></Icon>
