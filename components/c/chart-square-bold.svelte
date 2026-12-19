<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vt2s8cwgi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vt2s8cwgi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chart-square-bold" {...props}></Icon>
