<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_g3dmbxd.css';
import '../../css/h/hbs8iz4pf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="l_g3dmbxd"/><path class="hbs8iz4pf"/><line x1="9.5" x2="9.5" y1="10" y2="16"/><line x1="14.5" x2="14.5" y1="10" y2="16"/><line x1="8.5" x2="8.5" y1="19.5" y2="21"/><line x1="15.5" x2="15.5" y1="19.5" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:suitcase" {...props}></Icon>
