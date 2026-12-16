<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p3zlmh_uf.css';
import '../../css/e/e8r26q0hf.css';
import '../../css/a/afgh9xb8p.css';
import '../../css/o/ohvo4vb2l.css';
import '../../css/e/ewsw74bkb.css';
import '../../css/k/khgu_v2st.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p3zlmh_uf"/><path class="e8r26q0hf wm-k"/><path class="afgh9xb8p wm-s"/><path class="ohvo4vb2l wm-k"/><path class="ewsw74bkb wm-a"/><path class="khgu_v2st wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shopping-cart-x-sketch" {...props}></Icon>
