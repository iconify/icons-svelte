<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fnpc2_bgk.css';
import '../../css/x/xtte1nk9s.css';
import '../../css/g/gagfwfb5f.css';
import '../../css/n/n44x6hbho.css';
import '../../css/s/slnrswbaj.css';
import '../../css/v/vmdhctsss.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fnpc2_bgk"/><path class="xtte1nk9s"/><path class="gagfwfb5f"/><path class="n44x6hbho"/><path class="slnrswbaj"/><path class="vmdhctsss"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pointer-duotone" {...props}></Icon>
