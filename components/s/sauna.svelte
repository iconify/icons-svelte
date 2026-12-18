<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k523dfb5e.css';
import '../../css/s/s_5h31u6e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k523dfb5e"/><line x1="4.45" x2="14.55" y1="15.75" y2="15.75"/><line x1="11.5" x2="19.5" y1="12" y2="4"/><path class="s_5h31u6e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sauna" {...props}></Icon>
