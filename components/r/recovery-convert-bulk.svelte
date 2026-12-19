<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/l86mwbcyl.css';
import '../../css/v/vgdfj-0zd.css';
import '../../css/t/tk8u5kbfk.css';
import '../../css/s/sp4zmtpth.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="l86mwbcyl"/><path class="vgdfj-0zd"/><path class="tk8u5kbfk"/><path class="sp4zmtpth"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:recovery-convert-bulk" {...props}></Icon>
