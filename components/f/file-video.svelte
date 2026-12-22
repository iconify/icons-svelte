<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/v/vo4qmf9cp.css';
import '../../css/h/h5yspl0zz.css';
import '../../css/m/mdt2u9s_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="vo4qmf9cp"/><path class="h5yspl0zz"/><path class="mdt2u9s_f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:file-video" {...props}></Icon>
