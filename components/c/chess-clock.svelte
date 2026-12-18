<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dlsndcz2m.css';
import '../../css/a/arplw2bob.css';
import '../../css/c/cx9icivpi.css';
import '../../css/l/liwjcsbgv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dlsndcz2m"/><circle class="arplw2bob"/><circle class="cx9icivpi"/><path class="liwjcsbgv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chess-clock" {...props}></Icon>
