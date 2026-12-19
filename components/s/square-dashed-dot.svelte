<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kvb_y2bvd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kvb_y2bvd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-dashed-dot" {...props}></Icon>
