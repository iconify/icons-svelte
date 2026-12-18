<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tyefmdbgl.css';
import '../../css/m/mupbi1png.css';
import '../../css/t/tppqcnb5n.css';
import '../../css/g/gmx7oq6qe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tyefmdbgl"/><path class="mupbi1png"/><path class="tppqcnb5n"/><path class="gmx7oq6qe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:sticky-note" {...props}></Icon>
