<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/aq3ab_blb.css';
import '../../css/i/iq9-upg2x.css';
import '../../css/c/c7qdeqocm.css';
import '../../css/t/t_3_jebcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="aq3ab_blb"/><path class="iq9-upg2x"/><path class="c7qdeqocm wm-a"/><path class="t_3_jebcw wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:vr-headset-duo" {...props}></Icon>
