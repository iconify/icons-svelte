<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iw4za_bno.css';
import '../../css/e/eejuy2bog.css';
import '../../css/f/fxklxgb1c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iw4za_bno"/><circle class="eejuy2bog"/><path class="fxklxgb1c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chicken" {...props}></Icon>
