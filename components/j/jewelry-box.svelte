<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fdgd1cbra.css';
import '../../css/i/ibeu5lbrb.css';
import '../../css/q/qdtlovbab.css';
import '../../css/a/ar6c47b9l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="fdgd1cbra"/><rect class="ibeu5lbrb"/><path class="qdtlovbab"/><circle class="ar6c47b9l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:jewelry-box" {...props}></Icon>
