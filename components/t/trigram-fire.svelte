<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pu6vh9brx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pu6vh9brx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:trigram-fire" {...props}></Icon>
