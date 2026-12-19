<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w9g4i_r5o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w9g4i_r5o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mouse-dot-corner-right" {...props}></Icon>
