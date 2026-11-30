<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rih-4ybge.css';
import '../../css/o/oo2-9e0ny.css';
import '../../css/r/rorrx-bjs.css';
import '../../css/v/vi3n9iish.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rih-4ybge"/><path class="oo2-9e0ny"/><path class="rorrx-bjs"/><path class="vi3n9iish"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-a-duotone" {...props}></Icon>
