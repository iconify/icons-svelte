<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/uyyl9tyoq.css';
import '../../css/y/yifxxdboj.css';
import '../../css/f/f5ejbd6vb.css';
import '../../css/t/tc_33k29k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="uyyl9tyoq"/><path class="wm-s yifxxdboj"/><path class="f5ejbd6vb wm-k"/><path class="tc_33k29k wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:phone-plus-sketch" {...props}></Icon>
