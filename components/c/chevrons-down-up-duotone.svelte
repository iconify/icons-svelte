<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/drsri5bvd.css';
import '../../css/l/lram14bbl.css';
import '../../css/m/mii8a7b_n.css';
import '../../css/d/dli33qqtj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="drsri5bvd"/><path class="lram14bbl"/><path class="mii8a7b_n"/><path class="dli33qqtj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chevrons-down-up-duotone" {...props}></Icon>
