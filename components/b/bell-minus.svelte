<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xc3mclbtx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xc3mclbtx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bell-minus" {...props}></Icon>
