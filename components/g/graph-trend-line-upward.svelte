<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j9ybh9b0l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j9ybh9b0l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:graph-trend-line-upward" {...props}></Icon>
