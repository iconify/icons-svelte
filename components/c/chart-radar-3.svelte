<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wi_b7xu5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wi_b7xu5d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-radar-3" {...props}></Icon>
