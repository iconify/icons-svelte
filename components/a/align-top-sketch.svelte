<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/soakkhhiz.css';
import '../../css/p/ph23azb1p.css';
import '../../css/s/sgk94fr4r.css';
import '../../css/u/u8zwk5bze.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="soakkhhiz"/><path class="ph23azb1p wm-k"/><path class="sgk94fr4r wm-k"/><path class="u8zwk5bze wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:align-top-sketch" {...props}></Icon>
