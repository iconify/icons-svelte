<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xyy-i_bgx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xyy-i_bgx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:mountain-filled" {...props}></Icon>
