<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yyd5pxe0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yyd5pxe0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-js" {...props}></Icon>
