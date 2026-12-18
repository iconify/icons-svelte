<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g1nbhe1lh.css';
import '../../css/l/lgxiwgmzy.css';
import '../../css/b/bwfyn9d1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="g1nbhe1lh"/><path class="lgxiwgmzy"/><circle class="bwfyn9d1q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:money-clip" {...props}></Icon>
