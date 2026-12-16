<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cvws_57az.css';
import '../../css/g/g8wkq_xkw.css';
import '../../css/o/o12-1imzx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cvws_57az"/><path class="g8wkq_xkw wm-a"/><path class="o12-1imzx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:sim-card-duo" {...props}></Icon>
