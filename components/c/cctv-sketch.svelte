<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/c2z6_o6gu.css';
import '../../css/z/z4axd4bys.css';
import '../../css/k/k6glacc0g.css';
import '../../css/h/hh4qwkmyn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="c2z6_o6gu"/><path class="wm-k z4axd4bys"/><path class="k6glacc0g wm-k"/><path class="hh4qwkmyn wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:cctv-sketch" {...props}></Icon>
