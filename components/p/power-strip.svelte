<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ig3xvzfqd.css';
import '../../css/m/mgdbyqb2g.css';
import '../../css/l/lh_d7eb-v.css';
import '../../css/t/tj5pyvb6s.css';
import '../../css/n/nl1e_-b2w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ig3xvzfqd"/><circle class="mgdbyqb2g"/><circle class="lh_d7eb-v"/><circle class="tj5pyvb6s"/><path class="nl1e_-b2w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:power-strip" {...props}></Icon>
