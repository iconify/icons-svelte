<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p2yc8ibcm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p2yc8ibcm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-cloud" {...props}></Icon>
