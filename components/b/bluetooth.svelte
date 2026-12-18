<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/grr92qbhz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="grr92qbhz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bluetooth" {...props}></Icon>
