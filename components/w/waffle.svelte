<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bsljkie9s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bsljkie9s"/><line x1="9.5" x2="9.5" y1="4.52" y2="19.48"/><line x1="4.52" x2="19.48" y1="9.5" y2="9.5"/><line x1="14.5" x2="14.5" y1="4.52" y2="19.48"/><line x1="4.52" x2="19.48" y1="14.5" y2="14.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:waffle" {...props}></Icon>
