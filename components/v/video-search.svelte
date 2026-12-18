<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nw1prybkn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nw1prybkn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:video-search" {...props}></Icon>
