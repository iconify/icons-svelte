<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bv5jne_7b.css';
import '../../css/m/ma073nbaz.css';
import '../../css/u/uj4jcn_-m.css';
import '../../css/m/mxzk029nb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bv5jne_7b"/><path class="ma073nbaz"/><path class="uj4jcn_-m"/><path class="mxzk029nb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:person" {...props}></Icon>
