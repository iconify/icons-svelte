<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l8c81wbfc.css';
import '../../css/e/e5zoofbil.css';
import '../../css/a/ayxn8vbqc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l8c81wbfc"/><line x1="5.75" x2="18.25" y1="10.5" y2="10.5"/><rect class="e5zoofbil"/><rect class="ayxn8vbqc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:power-rack" {...props}></Icon>
