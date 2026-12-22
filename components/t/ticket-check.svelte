<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/n/n9f5zh5ki.css';
import '../../css/j/jkndrg20y.css';
import '../../css/l/lqj198tgx.css';
import '../../css/z/zcr1x735a.css';
import '../../css/k/k1iarubwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="n9f5zh5ki"/><path class="jkndrg20y"/><path class="lqj198tgx"/><path class="zcr1x735a"/><path class="k1iarubwk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:ticket-check" {...props}></Icon>
