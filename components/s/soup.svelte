<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ul817u2au.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ul817u2au"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:soup" {...props}></Icon>
