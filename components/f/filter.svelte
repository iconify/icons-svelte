<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t8m5okp5e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t8m5okp5e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:filter" {...props}></Icon>
