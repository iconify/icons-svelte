<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e1dc4kxno.css';
import '../../css/n/nb_catcjy.css';
import '../../css/m/mwgy38bvr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e1dc4kxno"/><path class="nb_catcjy"/><path class="mwgy38bvr"/><path class="e1dc4kxno"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bookmark-plus-duotone" {...props}></Icon>
