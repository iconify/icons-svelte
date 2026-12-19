<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q77n16b2h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q77n16b2h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-parent" {...props}></Icon>
