<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p8ejlc39z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p8ejlc39z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:iost-iost-bold" {...props}></Icon>
