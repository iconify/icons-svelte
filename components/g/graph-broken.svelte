<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gdlu72wgk.css';
import '../../css/u/u-nla-rff.css';
import '../../css/o/o7hjfebos.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gdlu72wgk"/><path class="u-nla-rff"/><path class="o7hjfebos"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:graph-broken" {...props}></Icon>
