<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/n/n73pbuwgr.css';
import '../../css/z/z1_2f3d9v.css';
import '../../css/u/uqf1bvbrx.css';
import '../../css/g/gfvy7wtre.css';
import '../../css/r/rn_r0qbmy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="n73pbuwgr"/><path class="z1_2f3d9v"/><path class="uqf1bvbrx"/><path class="gfvy7wtre"/><path class="rn_r0qbmy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:git-pull-request-draft-duotone" {...props}></Icon>
