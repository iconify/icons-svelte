<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zk3avd7zg.css';
import '../../css/n/ny_iprp7n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zk3avd7zg"/><line x1="4.05" x2="9.95" y1="15" y2="15"/><path class="ny_iprp7n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:uppercase" {...props}></Icon>
