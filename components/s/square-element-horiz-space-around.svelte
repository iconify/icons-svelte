<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z41vfgh0h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z41vfgh0h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-horiz-space-around" {...props}></Icon>
