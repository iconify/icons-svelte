<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ifpt6wnrx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ifpt6wnrx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:network-traffic-down" {...props}></Icon>
