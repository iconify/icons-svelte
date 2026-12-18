<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lwfd6so1j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lwfd6so1j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:freehand" {...props}></Icon>
