<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xy2g4bc3w.css';
import '../../css/n/n5jerv7mv.css';
import '../../css/b/b162apb4x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xy2g4bc3w"/><circle class="n5jerv7mv"/><path class="b162apb4x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tic-tac-toe" {...props}></Icon>
