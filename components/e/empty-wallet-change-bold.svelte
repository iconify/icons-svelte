<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m5xt3ob_b.css';
import '../../css/q/qp-vj2bnc.css';
import '../../css/e/ehg3g85bn.css';
import '../../css/k/k566qmb4f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m5xt3ob_b"/><path class="qp-vj2bnc"/><path class="ehg3g85bn"/><path class="k566qmb4f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:empty-wallet-change-bold" {...props}></Icon>
