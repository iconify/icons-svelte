<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zmd9icb4o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zmd9icb4o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ice-skate" {...props}></Icon>
