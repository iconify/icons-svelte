<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/th125_48b.css';
import '../../css/t/tb-33syjm.css';
import '../../css/b/b7x_ohb9z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="th125_48b"/><path class="tb-33syjm"/><circle class="b7x_ohb9z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sharpener" {...props}></Icon>
