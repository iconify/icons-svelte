<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wcd2cac7g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wcd2cac7g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:4-circles-cross" {...props}></Icon>
