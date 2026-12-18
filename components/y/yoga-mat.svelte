<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o7h6jveqa.css';
import '../../css/b/bvul5tb7d.css';
import '../../css/i/ip18zabfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="o7h6jveqa"/><path class="bvul5tb7d"/><path class="ip18zabfj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:yoga-mat" {...props}></Icon>
