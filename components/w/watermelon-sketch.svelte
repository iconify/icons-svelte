<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/um10p8-7j.css';
import '../../css/c/ckzox_oee.css';
import '../../css/w/whqdyd13w.css';
import '../../css/a/aezxtwb1c.css';
import '../../css/g/glc50fhbc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="um10p8-7j wm-k"/><path class="ckzox_oee wm-a"/><path class="whqdyd13w wm-k"/><path class="aezxtwb1c wm-a"/><path class="glc50fhbc wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:watermelon-sketch" {...props}></Icon>
