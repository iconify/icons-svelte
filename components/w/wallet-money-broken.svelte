<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h5_8buuca.css';
import '../../css/k/k4bvdn06c.css';
import '../../css/m/mqr5vjb2p.css';
import '../../css/d/dc5vknbtb.css';
import '../../css/y/yqlmo-jio.css';
import '../../css/c/ceup_8bbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h5_8buuca"/><path class="k4bvdn06c"/><path class="mqr5vjb2p"/><path class="dc5vknbtb"/><path class="yqlmo-jio"/><path class="ceup_8bbs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-money-broken" {...props}></Icon>
