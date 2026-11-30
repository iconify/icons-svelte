<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oq5zb4b0v.css';
import '../../css/t/tdkluy51h.css';
import '../../css/e/egbb448cf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oq5zb4b0v"/><path class="tdkluy51h"/><path class="egbb448cf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:test-tube" {...props}></Icon>
