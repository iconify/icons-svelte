<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_esbn90f.css';
import '../../css/u/u8wlsl2lq.css';
import '../../css/s/s-zwv5b5a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="l_esbn90f"/><rect class="u8wlsl2lq"/><path class="s-zwv5b5a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:glucose-meter" {...props}></Icon>
