<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pksy2bccv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pksy2bccv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-diagram" {...props}></Icon>
