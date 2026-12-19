<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o05rzsbks.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o05rzsbks"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-vert-points" {...props}></Icon>
