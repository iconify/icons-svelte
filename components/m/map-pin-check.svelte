<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wh93yjr-e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wh93yjr-e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-check" {...props}></Icon>
