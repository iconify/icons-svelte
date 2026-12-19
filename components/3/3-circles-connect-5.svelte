<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u-r1uywqu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u-r1uywqu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3-circles-connect-5" {...props}></Icon>
