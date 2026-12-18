<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l20m4hbyj.css';
import '../../css/k/kumcypbaw.css';
import '../../css/c/c8fgk5bsk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l20m4hbyj"/><path class="kumcypbaw"/><path class="c8fgk5bsk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-radial" {...props}></Icon>
