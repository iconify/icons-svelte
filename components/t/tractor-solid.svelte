<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bomtsbmpt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bomtsbmpt wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tractor-solid" {...props}></Icon>
