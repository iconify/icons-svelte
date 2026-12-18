<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ntggq092g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ntggq092g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:laptop-code" {...props}></Icon>
