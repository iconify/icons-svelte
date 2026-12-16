<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/l23t2tldt.css';
import '../../css/p/p4wup_eqo.css';
import '../../css/t/tef40lqus.css';
import '../../css/g/gd0i9cdxp.css';
import '../../css/l/lv78lib8e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="l23t2tldt wm-k"/><path class="p4wup_eqo wm-a"/><path class="tef40lqus wm-shadow"/><path class="gd0i9cdxp wm-k"/><path class="lv78lib8e wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chart-radar-engrave" {...props}></Icon>
