<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i5q4aqugf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i5q4aqugf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:star-sparkles-3" {...props}></Icon>
