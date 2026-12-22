<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/i/i23lnjb1f.css';
import '../../css/i/ia741-rbv.css';
import '../../css/v/vgefm5bwn.css';
import '../../css/v/v-a0ce1dh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="i23lnjb1f"/><path class="ia741-rbv"/><path class="vgefm5bwn"/><path class="v-a0ce1dh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:paintbrush-vertical" {...props}></Icon>
