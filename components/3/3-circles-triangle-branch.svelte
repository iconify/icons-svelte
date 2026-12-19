<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xxdjqfbaf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xxdjqfbaf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3-circles-triangle-branch" {...props}></Icon>
