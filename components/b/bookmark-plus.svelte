<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rsmsorbin.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rsmsorbin"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bookmark-plus" {...props}></Icon>
