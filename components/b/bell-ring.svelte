<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vo0ad6bpx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vo0ad6bpx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bell-ring" {...props}></Icon>
