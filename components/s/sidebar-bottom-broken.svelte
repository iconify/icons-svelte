<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k1h4gac-o.css';
import '../../css/d/d_ycp4b-s.css';
import '../../css/d/d05lbdbqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k1h4gac-o"/><path class="d_ycp4b-s"/><path class="k1h4gac-o"/><path class="d05lbdbqk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sidebar-bottom-broken" {...props}></Icon>
