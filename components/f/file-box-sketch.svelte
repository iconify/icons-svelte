<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jolsm6b2v.css';
import '../../css/t/ttr577bep.css';
import '../../css/l/lmxf25qvi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jolsm6b2v wm-a"/><path class="ttr577bep wm-k"/><path class="lmxf25qvi wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:file-box-sketch" {...props}></Icon>
