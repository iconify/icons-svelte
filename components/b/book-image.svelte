<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pr9prub_n.css';
import '../../css/o/ot8yzyb7e.css';
import '../../css/g/g4l3scc8i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pr9prub_n"/><path class="ot8yzyb7e"/><path class="g4l3scc8i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:book-image" {...props}></Icon>
