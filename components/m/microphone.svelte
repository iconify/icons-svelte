<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sb6pk9_pi.css';
import '../../css/i/ifzq_4btz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sb6pk9_pi"/><path class="ifzq_4btz"/><line x1="12" x2="12" y1="17.5" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:microphone" {...props}></Icon>
