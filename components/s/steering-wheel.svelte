<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/r/rzyzgqcqn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><circle class="rzyzgqcqn"/><line x1="3" x2="9.75" y1="12" y2="12"/><line x1="14.25" x2="21" y1="12" y2="12"/><line x1="12" x2="12" y1="14.25" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:steering-wheel" {...props}></Icon>
