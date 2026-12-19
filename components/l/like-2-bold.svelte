<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qgaupgo4s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qgaupgo4s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:like-2-bold" {...props}></Icon>
