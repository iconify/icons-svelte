<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m7ig-oy-g.css';
import '../../css/c/ceo3nwbas.css';
import '../../css/d/dxhadunkb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m7ig-oy-g"/><path class="ceo3nwbas"/><path class="dxhadunkb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:messages-broken" {...props}></Icon>
