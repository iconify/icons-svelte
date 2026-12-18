<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r8wxzetms.css';
import '../../css/q/qexqi5bar.css';
import '../../css/p/p2a29tbjw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r8wxzetms"/><circle class="qexqi5bar"/><path class="p2a29tbjw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:nurse" {...props}></Icon>
