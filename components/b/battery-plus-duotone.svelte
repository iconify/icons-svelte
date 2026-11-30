<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ip_w9gb5l.css';
import '../../css/c/c1si20bso.css';
import '../../css/k/kgugacbda.css';
import '../../css/m/mhemkvj0k.css';
import '../../css/p/p8yct170k.css';
import '../../css/q/qbd7gs0lw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ip_w9gb5l"/><path class="c1si20bso"/><path class="kgugacbda"/><path class="mhemkvj0k"/><path class="p8yct170k"/><path class="qbd7gs0lw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:battery-plus-duotone" {...props}></Icon>
