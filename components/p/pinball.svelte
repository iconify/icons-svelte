<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mx8haui6k.css';
import '../../css/y/yvz9c8brq.css';
import '../../css/i/ihkjtybdh.css';
import '../../css/u/u7aoll4do.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mx8haui6k"/><circle class="yvz9c8brq"/><circle class="ihkjtybdh"/><path class="u7aoll4do"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pinball" {...props}></Icon>
