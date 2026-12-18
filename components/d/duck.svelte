<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lwa84c-4g.css';
import '../../css/p/pokmqfbiq.css';
import '../../css/e/e11t4sd1u.css';
import '../../css/d/d813vbbyi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lwa84c-4g"/><path class="pokmqfbiq"/><circle class="e11t4sd1u"/><path class="d813vbbyi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:duck" {...props}></Icon>
