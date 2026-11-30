<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ux5rtfbwg.css';
import '../../css/s/s1ogurb9i.css';
import '../../css/b/bofsztbjw.css';
import '../../css/h/h5ljs8bra.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ux5rtfbwg"/><path class="ux5rtfbwg"/><path class="s1ogurb9i"/><path class="bofsztbjw"/><path class="h5ljs8bra"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sparkles-stars-duotone" {...props}></Icon>
