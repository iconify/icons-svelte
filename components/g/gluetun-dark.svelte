<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pfuc8x-4y.css';
import '../../css/y/ybdv5pk5z.css';
import '../../css/x/xv_prcb9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="pfuc8x-4y"/><path class="ybdv5pk5z"/><path class="xv_prcb9p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:gluetun-dark" {...props}></Icon>
