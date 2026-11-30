<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hltj-cyoq.css';
import '../../css/h/hnx-hhbrk.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/k/kdxyuyb3o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hltj-cyoq"/><path class="hnx-hhbrk"/><path class="sxs-rfblv"/><path class="kdxyuyb3o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zap-off" {...props}></Icon>
