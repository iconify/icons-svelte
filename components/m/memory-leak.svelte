<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ctl-hib4p.css';
import '../../css/h/hfqcspf5b.css';
import '../../css/l/lp2_c4b-n.css';
import '../../css/b/br-xjqb5z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ctl-hib4p"/><rect class="hfqcspf5b"/><rect class="lp2_c4b-n"/><path class="br-xjqb5z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:memory-leak" {...props}></Icon>
