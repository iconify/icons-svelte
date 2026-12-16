<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/m/mf29y2a-k.css';
import '../../css/c/c8f9g5btj.css';
import '../../css/g/gennuqb2o.css';
import '../../css/h/htxu21bvv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="mf29y2a-k"/><path class="c8f9g5btj wm-a"/><path class="gennuqb2o wm-k"/><path class="htxu21bvv wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:key-square-sketch" {...props}></Icon>
