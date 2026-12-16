<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z55a7-b2c.css';
import '../../css/f/fdd2xlbwr.css';
import '../../css/q/qs4xx3flm.css';
import '../../css/t/tk18cub5x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k z55a7-b2c"/><path class="fdd2xlbwr wm-k"/><path class="qs4xx3flm wm-k"/><path class="tk18cub5x wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:trumpet" {...props}></Icon>
