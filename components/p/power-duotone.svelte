<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m_jwnwxld.css';
import '../../css/a/azj37obeu.css';
import '../../css/u/uxoar_31z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m_jwnwxld"/><path class="azj37obeu"/><path class="uxoar_31z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:power-duotone" {...props}></Icon>
