<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g1dny5bdr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g1dny5bdr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:paint-bucket" {...props}></Icon>
