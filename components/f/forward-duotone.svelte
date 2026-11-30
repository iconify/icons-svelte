<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/znvy6ch8b.css';
import '../../css/q/quy78vbgm.css';
import '../../css/n/nvdxwbubx.css';
import '../../css/t/t7v5ahmne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="znvy6ch8b"/><path class="quy78vbgm"/><path class="nvdxwbubx"/><path class="t7v5ahmne"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:forward-duotone" {...props}></Icon>
