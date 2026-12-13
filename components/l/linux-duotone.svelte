<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e9yd1xw1g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e9yd1xw1g primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:linux-duotone" {...props}></Icon>
