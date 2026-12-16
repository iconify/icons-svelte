<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xsv4bgbnj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xsv4bgbnj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:postcard-solid" {...props}></Icon>
