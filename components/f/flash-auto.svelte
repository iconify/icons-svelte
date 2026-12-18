<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_rgk2b1n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_rgk2b1n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:flash-auto" {...props}></Icon>
