<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yur-fc_bt.css';
import '../../css/t/tm5yplbsn.css';
import '../../css/b/ban3khbqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="yur-fc_bt"/><path class="tm5yplbsn"/><line x1="12" x2="12" y1="13.75" y2="17.25"/><path class="ban3khbqi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:retro-microphone" {...props}></Icon>
