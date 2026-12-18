<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/c/cyn6e0b4h.css';
import '../../css/k/kshugnb0t.css';
import '../../css/q/q7j0vmh9z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="cyn6e0b4h"/><path class="kshugnb0t"/><path class="q7j0vmh9z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:info-square" {...props}></Icon>
