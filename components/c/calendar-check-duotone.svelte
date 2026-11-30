<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/irrffbcbq.css';
import '../../css/q/q7kpryb3v.css';
import '../../css/a/a8cyhwbdj.css';
import '../../css/j/j835zw5-z.css';
import '../../css/s/sn699doml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="irrffbcbq"/><path class="q7kpryb3v"/><path class="a8cyhwbdj"/><path class="irrffbcbq"/><path class="j835zw5-z"/><path class="sn699doml"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:calendar-check-duotone" {...props}></Icon>
