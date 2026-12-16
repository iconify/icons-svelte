<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/sv68v7fox.css';
import '../../css/h/hzf7unbsx.css';
import '../../css/o/obz6sw_dq.css';
import '../../css/j/jsz_1gutd.css';
import '../../css/w/wgviobw3s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="sv68v7fox wm-k"/><path class="hzf7unbsx wm-a"/><path class="obz6sw_dq wm-shadow"/><path class="jsz_1gutd wm-k"/><path class="wgviobw3s wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-cycling-engrave" {...props}></Icon>
