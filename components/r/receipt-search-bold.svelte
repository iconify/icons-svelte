<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qkchxm2_z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qkchxm2_z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-search-bold" {...props}></Icon>
