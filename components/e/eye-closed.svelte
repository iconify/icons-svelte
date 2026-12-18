<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zkixovt1i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zkixovt1i"/><line x1="17.3" x2="18.8" y1="11.58" y2="14.18"/><line x1="12" x2="12" y1="13" y2="16"/><line x1="6.7" x2="5.2" y1="11.58" y2="14.18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:eye-closed" {...props}></Icon>
