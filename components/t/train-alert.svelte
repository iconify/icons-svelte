<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/ba92glbau.css';
import '../../css/s/s5egqjbpr.css';
import '../../css/e/evk59hpdu.css';
import '../../css/c/cubv_ibhf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ba92glbau"/><rect class="s5egqjbpr"/><circle class="evk59hpdu"/><line x1="8" x2="6" y1="18" y2="21"/><path class="cubv_ibhf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:train-alert" {...props}></Icon>
