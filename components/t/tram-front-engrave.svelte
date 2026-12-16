<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/k1s5_fbuz.css';
import '../../css/q/qf_924fky.css';
import '../../css/e/ep3sutdtp.css';
import '../../css/e/ewj_elbwa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="k1s5_fbuz"/><path class="qf_924fky wm-shadow"/><path class="ep3sutdtp"/><path class="ewj_elbwa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tram-front-engrave" {...props}></Icon>
