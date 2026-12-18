<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a6iudu2tm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a6iudu2tm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:scorpion" {...props}></Icon>
