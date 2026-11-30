<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mpqdqb5zd.css';
import '../../css/v/vpt066koo.css';
import '../../css/p/pejvi_t2c.css';
import '../../css/b/bxa1b1bso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mpqdqb5zd"/><path class="vpt066koo"/><path class="pejvi_t2c"/><path class="bxa1b1bso"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gallery-horizontal-end-filled" {...props}></Icon>
