<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/l/l95sqsb1j.css';
import '../../css/r/rtx6_poif.css';
import '../../css/j/jjkin3rvb.css';
import '../../css/o/oejewbcik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="l95sqsb1j wm-shadow"/><path class="rtx6_poif wm-shadow"/><path class="jjkin3rvb"/><path class="oejewbcik"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:arrow-big-down" {...props}></Icon>
