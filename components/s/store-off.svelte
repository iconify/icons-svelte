<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kunwm-y6d.css';
import '../../css/g/gjqwdob4h.css';
import '../../css/o/ogor7vb_q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kunwm-y6d"/><path class="gjqwdob4h"/><path class="ogor7vb_q"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:store-off" {...props}></Icon>
