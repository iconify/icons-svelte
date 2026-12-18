<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p6kdgub6o.css';
import '../../css/d/dj2r-rbam.css';
import '../../css/s/sa7dqqb0v.css';
import '../../css/d/d2mfbvbtf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p6kdgub6o"/><line x1="8.5" x2="13.5" y1="18.5" y2="18.5"/><circle class="dj2r-rbam"/><circle class="sa7dqqb0v"/><path class="d2mfbvbtf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:airport-transfer" {...props}></Icon>
