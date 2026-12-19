<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xec6hub0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xec6hub0b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-arrow-up" {...props}></Icon>
