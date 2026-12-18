<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xvsj9obft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xvsj9obft"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:marquee-ellipse" {...props}></Icon>
