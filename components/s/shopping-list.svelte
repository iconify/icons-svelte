<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/z43bbkz0s.css';
import '../../css/k/k8e0vubqu.css';
import '../../css/p/pb8op5b7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z43bbkz0s"/><path class="k8e0vubqu"/><line x1="12.75" x2="16.75" y1="13" y2="13"/><circle class="pb8op5b7k"/><line x1="12.75" x2="15.25" y1="17.25" y2="17.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shopping-list" {...props}></Icon>
