<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2kvgvbvc.css';
import '../../css/o/oow5rsbzu.css';
import '../../css/j/jb30jnbsl.css';
import '../../css/g/garfggb5n.css';
import '../../css/a/aj-oybvfp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="oow5rsbzu wm-k"/><path class="jb30jnbsl"/><path class="garfggb5n"/><path class="aj-oybvfp wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:server-crash" {...props}></Icon>
