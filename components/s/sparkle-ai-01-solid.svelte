<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gy--j1kyh.css';
import '../../css/o/om8ew6g_s.css';
import '../../css/m/mfl_l-l0x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gy--j1kyh"/><path class="om8ew6g_s"/><path class="mfl_l-l0x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:sparkle-ai-01-solid" {...props}></Icon>
