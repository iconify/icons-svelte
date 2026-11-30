<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yecn97wti.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yecn97wti"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ghostty-logo" {...props}></Icon>
