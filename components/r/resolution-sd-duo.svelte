<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n0d-qlryu.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/k_280xbgm.css';
import '../../css/j/jt1c-mbvx.css';
import '../../css/y/yk_gmnbqh.css';
import '../../css/s/skag-ed6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n0d-qlryu secondary"/><g class="dt0cm9dhy primary"><path class="k_280xbgm"/><path class="jt1c-mbvx"/><path class="yk_gmnbqh"/><path class="skag-ed6v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:resolution-sd-duo" {...props}></Icon>
