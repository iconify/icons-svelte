<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/ik6t75xvk.css';
import '../../css/t/t0x0dqbkj.css';
import '../../css/n/n3dmfm6mi.css';
import '../../css/e/eq87rqidi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ik6t75xvk"/><path class="t0x0dqbkj wm-a"/><path class="n3dmfm6mi wm-k"/><path class="eq87rqidi wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:grid-3x3-sketch" {...props}></Icon>
