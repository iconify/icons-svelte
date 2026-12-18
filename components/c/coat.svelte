<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kxrc1yvml.css';
import '../../css/k/kcjntob6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kxrc1yvml"/><path class="kcjntob6l"/><line x1="7.4" x2="16.6" y1="13" y2="13"/><line x1="12" x2="12" y1="9" y2="20.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coat" {...props}></Icon>
