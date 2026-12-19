<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/h/hvz3slthe.css';
import '../../css/o/o6875ubne.css';
import '../../css/q/q--t1ib0v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="hvz3slthe"/><path class="o6875ubne"/></g><path class="q--t1ib0v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:drop-duotone" {...props}></Icon>
