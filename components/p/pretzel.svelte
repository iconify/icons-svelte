<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pceu_zb_z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pceu_zb_z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pretzel" {...props}></Icon>
