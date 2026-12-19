<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rjt3spv4k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rjt3spv4k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:service-monitoring-status" {...props}></Icon>
