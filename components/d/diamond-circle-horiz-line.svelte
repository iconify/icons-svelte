<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xfyb_0b4x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xfyb_0b4x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-circle-horiz-line" {...props}></Icon>
