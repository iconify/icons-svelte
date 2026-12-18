<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c2upbrz3b.css';
import '../../css/d/dpnoktbcr.css';
import '../../css/m/mab5jgdsw.css';
import '../../css/d/dcjsukb6w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c2upbrz3b"/><path class="dpnoktbcr"/><circle class="mab5jgdsw"/><path class="dcjsukb6w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:horse-riding" {...props}></Icon>
