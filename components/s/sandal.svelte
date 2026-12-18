<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m44-zibdy.css';
import '../../css/o/omd2f5_kl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m44-zibdy"/><path class="omd2f5_kl"/><line x1="4.25" x2="4.25" y1="6" y2="11.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sandal" {...props}></Icon>
