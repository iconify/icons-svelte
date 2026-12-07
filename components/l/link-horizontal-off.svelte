<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w7m0rrp2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w7m0rrp2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:link-horizontal-off" {...props}></Icon>
