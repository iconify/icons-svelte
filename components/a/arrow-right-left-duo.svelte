<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l6igl7bat.css';
import '../../css/k/kk7w_pb4p.css';
import '../../css/r/r1cc7gbse.css';
import '../../css/w/w869tzl5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l6igl7bat"/><path class="kk7w_pb4p wm-a"/><path class="r1cc7gbse"/><path class="w869tzl5h wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-right-left-duo" {...props}></Icon>
