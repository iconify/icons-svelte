<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yc3g08izg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k yc3g08izg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hand-helping-gloss" {...props}></Icon>
