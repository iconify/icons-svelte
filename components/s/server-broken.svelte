<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/r/rv5b55buk.css';
import '../../css/e/epby35bnc.css';
import '../../css/q/qg_lqb2mk.css';
import '../../css/u/uephp7bft.css';
import '../../css/o/o7reuj8aa.css';
import '../../css/b/bpz1e4blf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path pathLength="100" class="rv5b55buk"/><path pathLength="100" class="epby35bnc"/><path class="qg_lqb2mk"/><path class="uephp7bft"/><path class="o7reuj8aa"/><path class="bpz1e4blf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:server-broken" {...props}></Icon>
