<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/p/p0rryubjb.css';
import '../../css/o/o1hh-eb-k.css';
import '../../css/h/hs-r44b0c.css';
import '../../css/i/imfoshban.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="p0rryubjb"/><path class="o1hh-eb-k"/><path class="hs-r44b0c"/><path class="imfoshban"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:received-broken" {...props}></Icon>
