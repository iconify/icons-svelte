<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s2m7hvi_v.css';
import '../../css/w/wvfa_1nhk.css';
import '../../css/l/lu6qd2btp.css';
import '../../css/p/p79ql8b_d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s2m7hvi_v"/><path class="wvfa_1nhk"/><path class="lu6qd2btp"/><path class="p79ql8b_d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:toothbrush-duotone" {...props}></Icon>
