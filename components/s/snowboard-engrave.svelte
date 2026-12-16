<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/fbl-babix.css';
import '../../css/g/gmxk5fovp.css';
import '../../css/v/vgu8yivvc.css';
import '../../css/y/y-p5_8b4y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="fbl-babix wm-k"/><path class="gmxk5fovp wm-shadow"/><path class="vgu8yivvc wm-k"/><path class="wm-a y-p5_8b4y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:snowboard-engrave" {...props}></Icon>
