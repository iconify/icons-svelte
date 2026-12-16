<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/k84g8vwks.css';
import '../../css/h/h3cs5legb.css';
import '../../css/v/vpb8zqbmc.css';
import '../../css/q/qb2xu4b4x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="k84g8vwks"/><path class="h3cs5legb wm-k"/><path class="vpb8zqbmc wm-k"/><path class="qb2xu4b4x wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tram-front-sketch" {...props}></Icon>
