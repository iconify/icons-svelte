<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/u_cedqbzi.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/u/u45s2j4gf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="u_cedqbzi"/><path class="boz1ay-3b"/><path class="u45s2j4gf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-symlink" {...props}></Icon>
