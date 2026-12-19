<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u1sfxou2p.css';
import '../../css/u/uk_i23i_m.css';
import '../../css/m/mwspcrblc.css';
import '../../css/i/imb1_vbcb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u1sfxou2p"/><path class="uk_i23i_m"/><path class="mwspcrblc"/><path class="imb1_vbcb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:refresh-right-square-broken" {...props}></Icon>
