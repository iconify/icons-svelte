<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xuj4s9hhz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xuj4s9hhz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:data-transfer" {...props}></Icon>
