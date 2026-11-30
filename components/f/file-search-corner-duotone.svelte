<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f96x8-bxz.css';
import '../../css/m/mcd1xobeq.css';
import '../../css/u/u5wmu6hoi.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/k/kghw9cbfr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f96x8-bxz"/><path class="mcd1xobeq"/><path class="u5wmu6hoi"/><path class="boz1ay-3b"/><path class="kghw9cbfr"/><path class="mcd1xobeq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-search-corner-duotone" {...props}></Icon>
