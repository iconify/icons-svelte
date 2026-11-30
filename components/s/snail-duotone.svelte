<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vpyuvuc1x.css';
import '../../css/r/rjmf21bgm.css';
import '../../css/y/yt8h8efkc.css';
import '../../css/d/dgqcg4d3a.css';
import '../../css/d/d-9gzyk3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vpyuvuc1x"/><path class="rjmf21bgm"/><path class="vpyuvuc1x"/><path class="yt8h8efkc"/><path class="dgqcg4d3a"/><path class="d-9gzyk3f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:snail-duotone" {...props}></Icon>
