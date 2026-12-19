<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xyd9py0cw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xyd9py0cw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-tree-vert-circle" {...props}></Icon>
