<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/frqc3xudu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="frqc3xudu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:flash" {...props}></Icon>
