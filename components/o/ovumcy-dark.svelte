<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uz3hdgmrs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="uz3hdgmrs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:ovumcy-dark" {...props}></Icon>
