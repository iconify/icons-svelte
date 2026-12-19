<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wogvdqbnu.css';
import '../../css/i/ipdsinmlv.css';
import '../../css/l/l4b4glbap.css';
import '../../css/n/nh-ht0a3d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path pathLength="100" class="wogvdqbnu"/><path class="ipdsinmlv"/><path class="l4b4glbap"/><path class="nh-ht0a3d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:plug-broken" {...props}></Icon>
