<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yb1b3hllq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yb1b3hllq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cactus" {...props}></Icon>
