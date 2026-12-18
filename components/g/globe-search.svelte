<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/q-nv3xb8t.css';
import '../../css/c/c3ozsnbha.css';
import '../../css/m/mieitetne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="q-nv3xb8t"/><path class="c3ozsnbha"/><path class="mieitetne"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:globe-search" {...props}></Icon>
