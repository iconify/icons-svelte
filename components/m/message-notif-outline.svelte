<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/l2vcufbgg.css';
import '../../css/g/gqgjv8b1s.css';
import '../../css/x/xgbe5ycle.css';
import '../../css/t/t8s-emv0j.css';
import '../../css/b/bqaqb0xjy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="l2vcufbgg"/><path class="gqgjv8b1s"/><path class="xgbe5ycle"/><path class="t8s-emv0j"/><path class="bqaqb0xjy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-notif-outline" {...props}></Icon>
