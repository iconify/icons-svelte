<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ce3hqgewq.css';
import '../../css/o/obqf9mbim.css';
import '../../css/p/ppl22lbut.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ce3hqgewq"/><path class="obqf9mbim"/><path class="ppl22lbut"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:elliptical-trainer" {...props}></Icon>
