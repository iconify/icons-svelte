<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o3-3lh5bw.css';
import '../../css/w/wz0l1_bbs.css';
import '../../css/l/lou8h6wur.css';
import '../../css/o/ogh2ycb6p.css';
import '../../css/r/rp-9x7coi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o3-3lh5bw"/><path class="wz0l1_bbs"/><path class="lou8h6wur"/><path class="ogh2ycb6p"/><path class="rp-9x7coi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:color-swatch-broken" {...props}></Icon>
