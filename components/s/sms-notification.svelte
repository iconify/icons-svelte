<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/a/ay0cowbjk.css';
import '../../css/a/azl22vbap.css';
import '../../css/t/tigcffbmq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="ay0cowbjk"/><path class="azl22vbap"/><path class="tigcffbmq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-notification" {...props}></Icon>
