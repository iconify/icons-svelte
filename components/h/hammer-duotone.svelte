<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fhhot_bbq.css';
import '../../css/l/lo4ocebfl.css';
import '../../css/u/u66t0dnuu.css';
import '../../css/k/ke2es4e8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fhhot_bbq"/><path class="lo4ocebfl"/><path class="u66t0dnuu"/><path class="ke2es4e8t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hammer-duotone" {...props}></Icon>
