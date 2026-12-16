<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/cqo824_fs.css';
import '../../css/m/mi5mk-bui.css';
import '../../css/k/kesechb0w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="cqo824_fs"/><path class="mi5mk-bui wm-k"/><path class="kesechb0w wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:smartphone-lock-sketch" {...props}></Icon>
