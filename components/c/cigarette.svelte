<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/of4v19wqj.css';
import '../../css/b/b4k0smbsg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="of4v19wqj"/><line x1="7.5" x2="7.5" y1="13" y2="18"/><path class="b4k0smbsg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cigarette" {...props}></Icon>
