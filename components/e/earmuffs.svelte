<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eye3pcb2l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eye3pcb2l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:earmuffs" {...props}></Icon>
