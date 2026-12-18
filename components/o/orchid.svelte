<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wi5aewn2p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wi5aewn2p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:orchid" {...props}></Icon>
