<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gpsxrkbkf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gpsxrkbkf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:filter-funnel-plus" {...props}></Icon>
