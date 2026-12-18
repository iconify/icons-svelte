<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a-vmczbum.css';
import '../../css/k/k7ffaaber.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="a-vmczbum"/><line x1="10.5" x2="13.5" y1="7.5" y2="7.5"/><path class="k7ffaaber"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:access-point" {...props}></Icon>
