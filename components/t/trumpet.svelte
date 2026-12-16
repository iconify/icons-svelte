<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/v/vw6vqtb4g.css';
import '../../css/l/l6dwut3ix.css';
import '../../css/z/zhjp9m4fu.css';
import '../../css/o/otllgsdnp.css';
import '../../css/f/frqskcwbm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="vw6vqtb4g"/><path class="l6dwut3ix wm-shine"/><path class="wm-k zhjp9m4fu"/><path class="otllgsdnp wm-a"/><path class="frqskcwbm wm-deco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:trumpet" {...props}></Icon>
