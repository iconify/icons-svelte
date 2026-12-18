<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uf1t2nivg.css';
import '../../css/h/hxfdokbbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uf1t2nivg"/><line x1="5" x2="5" y1="16.75" y2="20.5"/><path class="hxfdokbbi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gateway" {...props}></Icon>
