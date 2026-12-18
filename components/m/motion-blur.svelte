<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kcpr81b4i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="kcpr81b4i"/><line x1="5" x2="9.75" y1="7.5" y2="7.5"/><line x1="2.75" x2="7.25" y1="12" y2="12"/><line x1="5" x2="9.75" y1="16.5" y2="16.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:motion-blur" {...props}></Icon>
