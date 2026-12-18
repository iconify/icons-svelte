<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/i/i49hql5-s.css';
import '../../css/i/icz2knz4k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><circle class="i49hql5-s"/><path class="icz2knz4k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:beach-ball" {...props}></Icon>
