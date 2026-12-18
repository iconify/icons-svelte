<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rvv506-nr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="rvv506-nr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tanium-atlas-dark" {...props}></Icon>
