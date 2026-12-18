<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/levm390si.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="levm390si"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:swim-fins" {...props}></Icon>
