<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ij7e0bbik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ij7e0bbik"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:palm-scan" {...props}></Icon>
