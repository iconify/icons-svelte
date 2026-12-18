<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/ks1qh0ghk.css';
import '../../css/w/wxcw1cbvh.css';
import '../../css/e/ex0z9y7ua.css';
import '../../css/y/yjmyxpr9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ks1qh0ghk"/><path class="wxcw1cbvh"/><circle class="ex0z9y7ua"/><circle class="yjmyxpr9n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wheelchair" {...props}></Icon>
