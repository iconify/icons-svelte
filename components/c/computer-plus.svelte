<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/znyw_fb6c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="znyw_fb6c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:computer-plus" {...props}></Icon>
