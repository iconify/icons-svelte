<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dmzym1b7e.css';
import '../../css/z/z3xb2ebsl.css';
import '../../css/y/yvx90tbmf.css';
import '../../css/p/pgrmf7kuf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dmzym1b7e"/><path class="z3xb2ebsl"/><path class="yvx90tbmf"/><path class="pgrmf7kuf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-pen-filled" {...props}></Icon>
