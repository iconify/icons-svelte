<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xv-va0bxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xv-va0bxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-diagram-2" {...props}></Icon>
