<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gy28wzbkg.css';
import '../../css/k/kphzc2v8l.css';
import '../../css/v/v8dmqr8tj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gy28wzbkg"/><path class="kphzc2v8l"/><line x1="6.75" x2="10.25" y1="13" y2="13"/><path class="v8dmqr8tj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ad" {...props}></Icon>
