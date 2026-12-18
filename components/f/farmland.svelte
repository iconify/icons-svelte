<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zt7kqx0dn.css';
import '../../css/o/o6hykmb1s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zt7kqx0dn"/><line x1="10.25" x2="9" y1="11.5" y2="20.5"/><line x1="13.75" x2="15" y1="11.5" y2="20.5"/><path class="o6hykmb1s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:farmland" {...props}></Icon>
