<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ydl69zaxv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ydl69zaxv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:sable-matrix-dark" {...props}></Icon>
