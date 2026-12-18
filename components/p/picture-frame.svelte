<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pp1jh9bup.css';
import '../../css/x/x2ao_gwjw.css';
import '../../css/d/d8uyrg-qy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="pp1jh9bup"/><rect class="x2ao_gwjw"/><path class="d8uyrg-qy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:picture-frame" {...props}></Icon>
