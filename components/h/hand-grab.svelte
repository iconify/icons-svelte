<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x6ct3dbzc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k x6ct3dbzc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hand-grab" {...props}></Icon>
