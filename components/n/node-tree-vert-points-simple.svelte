<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uz-nh5ban.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uz-nh5ban"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-vert-points-simple" {...props}></Icon>
