<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xaqlc_bwo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xaqlc_bwo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:app-window-x" {...props}></Icon>
