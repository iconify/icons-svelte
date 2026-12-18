<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wgv39ubfy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wgv39ubfy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sd-card" {...props}></Icon>
