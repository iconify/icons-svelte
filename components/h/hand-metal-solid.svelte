<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v6bd9gbhw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v6bd9gbhw wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hand-metal-solid" {...props}></Icon>
