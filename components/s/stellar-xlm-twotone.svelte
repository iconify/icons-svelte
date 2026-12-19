<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/r/r4_1_4dut.css';
import '../../css/s/s625zab_u.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/h/hb469d-7y.css';
import '../../css/s/sp0wl-b6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="r4_1_4dut"/><path class="s625zab_u"/><g class="n52mgrb1s"><path class="hb469d-7y"/><path class="sp0wl-b6v"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:stellar-xlm-twotone" {...props}></Icon>
