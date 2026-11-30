<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vho3xwbtm.css';
import '../../css/w/w7yigxb1w.css';
import '../../css/o/ou7yjlb1b.css';
import '../../css/s/sxs-rfblv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vho3xwbtm"/><path class="w7yigxb1w"/><path class="ou7yjlb1b"/><path class="sxs-rfblv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pencil-off" {...props}></Icon>
