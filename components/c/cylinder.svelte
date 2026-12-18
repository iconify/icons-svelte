<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m9p92up1o.css';
import '../../css/c/cy7hgibrj.css';
import '../../css/m/m5j3jabft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m9p92up1o"/><path class="cy7hgibrj"/><path class="m5j3jabft"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cylinder" {...props}></Icon>
