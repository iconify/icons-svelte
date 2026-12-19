<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/m/m1s_nzbgw.css';
import '../../css/l/lv8847b2q.css';
import '../../css/w/wfnff9_mx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><g class="n52mgrb1s"><path class="m1s_nzbgw"/><path class="lv8847b2q"/></g><path class="wfnff9_mx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:login-twotone" {...props}></Icon>
