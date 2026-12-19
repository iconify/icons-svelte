<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ys26hdwfx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ys26hdwfx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chart-column" {...props}></Icon>
