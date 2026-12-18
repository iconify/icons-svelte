<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qnzfkkw5i.css';
import '../../css/j/jys1r2sds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qnzfkkw5i"/><line x1="12" x2="12" y1="6.5" y2="9"/><path class="jys1r2sds"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:corkscrew" {...props}></Icon>
