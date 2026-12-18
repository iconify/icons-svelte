<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/l/lym1gcc5x.css';
import '../../css/u/ug-jw4xnp.css';
import '../../css/n/nfmnqebwv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><line x1="7" x2="11" y1="9.25" y2="9.25"/><circle class="lym1gcc5x"/><line x1="13" x2="17" y1="9.25" y2="9.25"/><circle class="ug-jw4xnp"/><path class="nfmnqebwv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:unamused" {...props}></Icon>
