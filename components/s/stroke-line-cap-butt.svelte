<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/q9dknlojm.css';
import '../../css/h/hm0k6vjes.css';
import '../../css/j/jkzz9xjfs.css';
import '../../css/w/w1wsb1_gf.css';
import '../../css/d/dmf-ucc8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="q9dknlojm"/><path class="hm0k6vjes"/><path class="jkzz9xjfs"/><path class="w1wsb1_gf"/><path class="dmf-ucc8f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stroke-line-cap-butt" {...props}></Icon>
