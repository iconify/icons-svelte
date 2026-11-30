<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lntmlsbgf.css';
import '../../css/a/al16w2cvh.css';
import '../../css/j/j6tc-lboc.css';
import '../../css/b/bsjwi-_4k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lntmlsbgf"/><path class="al16w2cvh"/><path class="j6tc-lboc"/><path class="bsjwi-_4k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:undo-duotone" {...props}></Icon>
