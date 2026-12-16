<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/l2u-0zbpo.css';
import '../../css/s/sz4szq43x.css';
import '../../css/t/t8z1zzb7g.css';
import '../../css/t/ts8rdcbfp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="l2u-0zbpo"/><path class="sz4szq43x wm-a"/><path class="t8z1zzb7g wm-k"/><path class="ts8rdcbfp wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:sun-snow-sketch" {...props}></Icon>
