<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_o7lpb1o.css';
import '../../css/c/clsz8j5oe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_o7lpb1o"/><path class="clsz8j5oe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:link-slant-duo-stroke" {...props}></Icon>
