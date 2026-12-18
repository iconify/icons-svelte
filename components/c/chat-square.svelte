<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uqcw46b6g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uqcw46b6g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chat-square" {...props}></Icon>
