<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wvo7txbkg.css';
import '../../css/k/kzfgoxbwe.css';
import '../../css/f/fc05a-b1a.css';
import '../../css/x/xmxgg-c-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wvo7txbkg"/><path class="kzfgoxbwe"/><path class="fc05a-b1a"/><path class="xmxgg-c-p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-circle-twotone" {...props}></Icon>
