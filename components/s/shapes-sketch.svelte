<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/h6p607ikw.css';
import '../../css/z/zhjft9lnl.css';
import '../../css/p/pn2mdibhd.css';
import '../../css/e/eu810cmpd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="h6p607ikw"/><path class="wm-k zhjft9lnl"/><path class="pn2mdibhd wm-k"/><path class="eu810cmpd wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shapes-sketch" {...props}></Icon>
