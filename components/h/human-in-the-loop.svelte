<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/keo5smpta.css';
import '../../css/f/fnuofog1e.css';
import '../../css/k/kz9qc0sgp.css';
import '../../css/o/ofw_rqavy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="keo5smpta"/><path class="fnuofog1e"/><circle class="kz9qc0sgp"/><path class="ofw_rqavy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:human-in-the-loop" {...props}></Icon>
