<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bj2n78bfa.css';
import '../../css/f/f6qq51jnz.css';
import '../../css/s/sdswpzb7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bj2n78bfa"/><path class="f6qq51jnz wm-a"/><path class="sdswpzb7r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:flask-round-duo" {...props}></Icon>
