<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/big0zwj_w.css';
import '../../css/y/yrllf1bki.css';
import '../../css/p/pt3g7kddl.css';
import '../../css/l/lulvdr1cj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="big0zwj_w"/><path class="wm-a yrllf1bki"/><path class="pt3g7kddl"/><path class="lulvdr1cj wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shoe-duo" {...props}></Icon>
