<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xsi6tvlto.css';
import '../../css/k/kp-k2nivq.css';
import '../../css/g/gjba8cbzj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xsi6tvlto"/><path clip-rule="evenodd" class="kp-k2nivq"/><path class="gjba8cbzj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:calendar-day-first-filled" {...props}></Icon>
