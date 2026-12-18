<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yms5d9bsd.css';
import '../../css/t/tuabb2bji.css';
import '../../css/j/jmxpclb3m.css';
import '../../css/k/k1lkxhbgc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yms5d9bsd"/><path class="tuabb2bji"/><circle class="jmxpclb3m"/><circle class="k1lkxhbgc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:geology" {...props}></Icon>
