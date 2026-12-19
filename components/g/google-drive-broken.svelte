<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/d/dyfqpr-vw.css';
import '../../css/p/p0xz1lbuq.css';
import '../../css/u/un-u2eqmf.css';
import '../../css/u/u4d8gmb1m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="dyfqpr-vw"/><path class="p0xz1lbuq"/><path class="un-u2eqmf"/><path class="u4d8gmb1m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:google-drive-broken" {...props}></Icon>
