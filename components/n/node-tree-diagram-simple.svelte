<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yaeewiupj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yaeewiupj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-diagram-simple" {...props}></Icon>
