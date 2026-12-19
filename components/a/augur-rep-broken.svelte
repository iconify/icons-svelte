<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/t_abq_bns.css';
import '../../css/w/wzwkz1bxe.css';
import '../../css/u/uhylgybmb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t_abq_bns"/><path class="wzwkz1bxe"/><path class="uhylgybmb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:augur-rep-broken" {...props}></Icon>
