<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rq0jioj_b.css';
import '../../css/f/f-c1j0pgo.css';
import '../../css/l/lsa8nwb0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rq0jioj_b"/><path class="f-c1j0pgo"/><path class="lsa8nwb0b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pen-line-filled" {...props}></Icon>
