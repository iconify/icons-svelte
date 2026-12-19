<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/buw6aibjf.css';
import '../../css/r/rlgz_hgem.css';
import '../../css/t/tprg6ib3t.css';
import '../../css/n/n_y7gyxmg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="buw6aibjf"/><path class="rlgz_hgem"/><path class="tprg6ib3t"/><path class="n_y7gyxmg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:simcard-outline" {...props}></Icon>
