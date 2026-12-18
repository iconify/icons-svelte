<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xbkujbcjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xbkujbcjn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:filter" {...props}></Icon>
