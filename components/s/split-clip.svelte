<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xnq1wsb6g.css';
import '../../css/g/gf6u3gxcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xnq1wsb6g"/><rect class="gf6u3gxcw"/><line x1="12" x2="12" y1="3" y2="5.5"/><line x1="12" x2="12" y1="9" y2="15"/><line x1="12" x2="12" y1="18.5" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:split-clip" {...props}></Icon>
