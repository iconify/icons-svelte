<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/kc8k4qb4s.css';
import '../../css/s/s2t7svbej.css';
import '../../css/d/d86ec77mw.css';
import '../../css/m/mvmbodbxg.css';
import '../../css/y/ycd9ybchc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="kc8k4qb4s wm-k"/><path class="s2t7svbej wm-s"/><path class="d86ec77mw wm-shadow"/><path class="mvmbodbxg wm-k"/><path class="wm-s ycd9ybchc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:heater-engrave" {...props}></Icon>
