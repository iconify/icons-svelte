<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h-e7xbzdh.css';
import '../../css/q/qk4nl6bac.css';
import '../../css/m/mzvffr2yi.css';
import '../../css/v/vamvngf3s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h-e7xbzdh"/><path class="qk4nl6bac"/><path class="mzvffr2yi"/><path class="vamvngf3s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:quote-up-outline" {...props}></Icon>
