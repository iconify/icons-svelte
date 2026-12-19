<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ropefl7ex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ropefl7ex"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-key" {...props}></Icon>
