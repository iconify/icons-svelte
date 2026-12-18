<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/eaa22g_uu.css';
import '../../css/s/s29q_5bdg.css';
import '../../css/b/bpnc_ebor.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="eaa22g_uu"/><path class="s29q_5bdg"/><path class="bpnc_ebor"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:asterisk" {...props}></Icon>
