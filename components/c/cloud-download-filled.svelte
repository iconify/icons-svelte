<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hv6w96v4y.css';
import '../../css/d/d3rwds22f.css';
import '../../css/e/erumosb7x.css';
import '../../css/a/a171m_bbe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hv6w96v4y"/><path class="d3rwds22f"/><path class="erumosb7x"/><path class="a171m_bbe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloud-download-filled" {...props}></Icon>
