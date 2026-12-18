<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o-ubi_rkq.css';
import '../../css/s/shvec_xgt.css';
import '../../css/p/peiq2hfxm.css';
import '../../css/q/qe0ge2atx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="o-ubi_rkq"/><circle class="shvec_xgt"/><circle class="peiq2hfxm"/><path class="qe0ge2atx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cooling-fan" {...props}></Icon>
