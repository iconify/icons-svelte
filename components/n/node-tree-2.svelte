<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ngp-ywb1h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ngp-ywb1h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-2" {...props}></Icon>
