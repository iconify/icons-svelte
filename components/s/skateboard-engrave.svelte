<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jvrm-5bkr.css';
import '../../css/z/z_n5pac8h.css';
import '../../css/t/tg6o1k29d.css';
import '../../css/n/nh_zwpf9b.css';
import '../../css/i/isytf8tgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jvrm-5bkr wm-k"/><path class="wm-a z_n5pac8h"/><path class="tg6o1k29d wm-shadow"/><path class="nh_zwpf9b wm-k"/><path class="isytf8tgh wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:skateboard-engrave" {...props}></Icon>
