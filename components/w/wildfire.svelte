<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q70pah9jb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q70pah9jb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wildfire" {...props}></Icon>
