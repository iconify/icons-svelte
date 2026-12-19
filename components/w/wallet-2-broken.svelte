<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qe52kqb2d.css';
import '../../css/d/dc5vknbtb.css';
import '../../css/p/pnjmg5k0g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qe52kqb2d"/><path class="dc5vknbtb"/><path class="pnjmg5k0g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-2-broken" {...props}></Icon>
