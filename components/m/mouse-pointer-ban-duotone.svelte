<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r19yuzbka.css';
import '../../css/t/tvo4jqbvm.css';
import '../../css/s/sdxal4b7h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="r19yuzbka"/><path class="tvo4jqbvm"/><path class="r19yuzbka"/><path class="tvo4jqbvm"/><path class="sdxal4b7h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mouse-pointer-ban-duotone" {...props}></Icon>
