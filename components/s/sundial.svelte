<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pq_-zd4kk.css';
import '../../css/i/iwovs3gik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pq_-zd4kk"/><path class="iwovs3gik"/><line x1="12" x2="6.5" y1="16" y2="17.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sundial" {...props}></Icon>
