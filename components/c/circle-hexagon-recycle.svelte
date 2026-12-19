<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xh5z2xbtr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xh5z2xbtr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-hexagon-recycle" {...props}></Icon>
