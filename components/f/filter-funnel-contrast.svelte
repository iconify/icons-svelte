<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v9dpwobwb.css';
import '../../css/s/srtrwpbcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v9dpwobwb"/><path class="srtrwpbcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-funnel-contrast" {...props}></Icon>
