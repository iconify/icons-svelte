<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/r/rafjvdxaw.css';
import '../../css/b/b9nktyb0u.css';
import '../../css/c/c_yq9tbul.css';
import '../../css/x/xis68psnw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="rafjvdxaw"/><path class="b9nktyb0u"/><path class="c_yq9tbul"/><path class="xis68psnw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:forest-duotone" {...props}></Icon>
