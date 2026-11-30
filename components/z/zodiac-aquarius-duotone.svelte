<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/chrxt0_6x.css';
import '../../css/a/ar9xdqvbz.css';
import '../../css/a/ah6i1ebya.css';
import '../../css/t/tzgjucbbh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="chrxt0_6x"/><path class="ar9xdqvbz"/><path class="ah6i1ebya"/><path class="tzgjucbbh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zodiac-aquarius-duotone" {...props}></Icon>
