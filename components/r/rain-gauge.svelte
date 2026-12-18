<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bn36fpbcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bn36fpbcl"/><line x1="9" x2="11" y1="11.5" y2="11.5"/><line x1="9" x2="11" y1="15" y2="15"/><line x1="13" x2="15" y1="18" y2="18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:rain-gauge" {...props}></Icon>
