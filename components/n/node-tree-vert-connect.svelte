<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ov9ytgbzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ov9ytgbzy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-vert-connect" {...props}></Icon>
