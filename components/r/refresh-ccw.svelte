<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fjwkatbnt.css';
import '../../css/k/kmhyeqb-w.css';
import '../../css/k/k14n1mg7n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fjwkatbnt"/><path class="kmhyeqb-w"/><path class="k14n1mg7n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:refresh-ccw" {...props}></Icon>
