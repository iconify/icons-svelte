<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/djn6lybgu.css';
import '../../css/r/rp1b-7bpf.css';
import '../../css/t/t-67tfh7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="djn6lybgu"/><rect class="rp1b-7bpf"/><path class="t-67tfh7k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:electric-meter" {...props}></Icon>
