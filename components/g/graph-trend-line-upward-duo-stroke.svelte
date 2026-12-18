<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rfg9psbtb.css';
import '../../css/q/qjj2t6poe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rfg9psbtb"/><path class="qjj2t6poe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:graph-trend-line-upward-duo-stroke" {...props}></Icon>
