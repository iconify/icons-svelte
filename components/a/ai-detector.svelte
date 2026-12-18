<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wb5q6nm7e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wb5q6nm7e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ai-detector" {...props}></Icon>
