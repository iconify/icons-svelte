<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/q/q5c0racyg.css';
import '../../css/t/t2zwopbjg.css';
import '../../css/g/gr1ii3bgw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="q5c0racyg"/><path class="t2zwopbjg wm-shadow"/><path class="gr1ii3bgw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-big-down-engrave" {...props}></Icon>
