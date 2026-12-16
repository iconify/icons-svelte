<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n1lsf0bnc.css';
import '../../css/a/am4caf5_m.css';
import '../../css/g/g0279mbgu.css';
import '../../css/l/lu9lwab4l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="n1lsf0bnc"><path class="am4caf5_m"/><path class="g0279mbgu wm-a"/><path class="lu9lwab4l wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hospital-bed-solid" {...props}></Icon>
