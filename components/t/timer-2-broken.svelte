<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/evd_udn_h.css';
import '../../css/b/bz_gadczn.css';
import '../../css/j/jge6y-rmh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="evd_udn_h"/><path class="bz_gadczn"/><path class="jge6y-rmh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:timer-2-broken" {...props}></Icon>
