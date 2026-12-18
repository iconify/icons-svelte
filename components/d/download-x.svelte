<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wl7yhvb_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wl7yhvb_a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:download-x" {...props}></Icon>
