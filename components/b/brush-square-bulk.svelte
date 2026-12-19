<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bky1k3b6d.css';
import '../../css/p/plisy6bhg.css';
import '../../css/p/pv_xfzfpd.css';
import '../../css/u/uoef0ib7i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bky1k3b6d"/><path class="plisy6bhg"/><path class="pv_xfzfpd"/><path class="uoef0ib7i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:brush-square-bulk" {...props}></Icon>
