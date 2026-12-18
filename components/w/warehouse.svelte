<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/is42sibxz.css';
import '../../css/x/xxv79d17d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="is42sibxz"/><path class="xxv79d17d"/><line x1="7" x2="17" y1="14" y2="14"/><line x1="7" x2="17" y1="17.5" y2="17.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:warehouse" {...props}></Icon>
