<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/irrffbcbq.css';
import '../../css/m/m_ednubfs.css';
import '../../css/x/xsrk1_bvm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="irrffbcbq"/><path class="irrffbcbq"/><path class="m_ednubfs"/><path class="xsrk1_bvm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dice-two-duotone" {...props}></Icon>
