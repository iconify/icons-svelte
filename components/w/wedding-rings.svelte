<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/ye75ecewi.css';
import '../../css/t/tiq2rsbgo.css';
import '../../css/y/ybbzr8bjs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ye75ecewi"/><circle class="tiq2rsbgo"/><path class="ybbzr8bjs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wedding-rings" {...props}></Icon>
