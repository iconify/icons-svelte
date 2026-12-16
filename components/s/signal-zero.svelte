<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m663c_bcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m663c_bcp wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:signal-zero" {...props}></Icon>
