<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dm2mr_bpw.css';
import '../../css/r/rh9_mpb3r.css';
import '../../css/m/m-j9a-dpc.css';
import '../../css/q/qkllh3m2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dm2mr_bpw"/><path class="rh9_mpb3r"/><path class="m-j9a-dpc"/><path class="qkllh3m2d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wifi-square-twotone" {...props}></Icon>
