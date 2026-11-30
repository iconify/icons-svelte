<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j_x8czbcg.css';
import '../../css/c/c2tfz8q7n.css';
import '../../css/k/kw9vwzbec.css';
import '../../css/w/wzwe89bpc.css';
import '../../css/u/ubqedtzco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j_x8czbcg"/><path class="c2tfz8q7n"/><path class="kw9vwzbec"/><path class="wzwe89bpc"/><path class="ubqedtzco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-user-filled" {...props}></Icon>
