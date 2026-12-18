<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qtvc0sbdu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qtvc0sbdu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bluetooth-search" {...props}></Icon>
