<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xzo2hfboc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xzo2hfboc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:star-sparkle-2" {...props}></Icon>
