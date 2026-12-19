<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vwcsm2b0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vwcsm2b0z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-count" {...props}></Icon>
