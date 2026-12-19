<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bplkmybvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bplkmybvx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse-arrows-line-vert" {...props}></Icon>
