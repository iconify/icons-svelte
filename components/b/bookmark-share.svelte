<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f1bd6tb4h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f1bd6tb4h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bookmark-share" {...props}></Icon>
