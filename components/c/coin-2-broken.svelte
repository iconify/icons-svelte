<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/exfloshuv.css';
import '../../css/d/dus_6_b1z.css';
import '../../css/w/w6ob0gbti.css';
import '../../css/t/tyo1q-bgh.css';
import '../../css/v/vx36rhbka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="exfloshuv"/><path class="dus_6_b1z"/><path class="w6ob0gbti"/><path class="tyo1q-bgh"/><path class="vx36rhbka"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:coin-2-broken" {...props}></Icon>
