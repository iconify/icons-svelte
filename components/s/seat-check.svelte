<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w6p7k4b6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w6p7k4b6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:seat-check" {...props}></Icon>
