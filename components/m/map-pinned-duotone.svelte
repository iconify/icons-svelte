<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cwr3bm00y.css';
import '../../css/l/lxcvytbme.css';
import '../../css/o/ogahqnwjw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cwr3bm00y"/><path class="cwr3bm00y"/><path class="lxcvytbme"/><path class="ogahqnwjw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:map-pinned-duotone" {...props}></Icon>
