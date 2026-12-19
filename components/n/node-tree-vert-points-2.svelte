<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g6na8q0ah.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g6na8q0ah"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-vert-points-2" {...props}></Icon>
