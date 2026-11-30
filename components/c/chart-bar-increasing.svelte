<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/i/ilqv3bb0i.css';
import '../../css/a/ar6q_hbxa.css';
import '../../css/i/i58dq7vfd.css';
import '../../css/j/jv9_y8bbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="ilqv3bb0i"/><path class="ar6q_hbxa"/><path class="i58dq7vfd"/><path class="jv9_y8bbs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-bar-increasing" {...props}></Icon>
