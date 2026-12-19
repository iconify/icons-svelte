<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rsdp1xblt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rsdp1xblt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-left-corner" {...props}></Icon>
