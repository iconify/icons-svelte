<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jl6z83j5x.css';
import '../../css/w/wd-bv-4yv.css';
import '../../css/p/pwpf83bor.css';
import '../../css/k/kj0md7bxm.css';
import '../../css/x/xds43894o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jl6z83j5x"/><path class="wd-bv-4yv"/><path class="pwpf83bor"/><path class="kj0md7bxm"/><path class="xds43894o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-down-z-a" {...props}></Icon>
