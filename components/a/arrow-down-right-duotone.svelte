<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d7d4yqbll.css';
import '../../css/g/gwh0254tr.css';
import '../../css/u/u_9s0ebsj.css';
import '../../css/m/m_ucj_dkt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d7d4yqbll"/><path class="gwh0254tr"/><path class="u_9s0ebsj"/><path class="m_ucj_dkt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-down-right-duotone" {...props}></Icon>
