<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z5cwmjbfa.css';
import '../../css/c/cya2h9bxi.css';
import '../../css/g/gsl5knvuq.css';
import '../../css/x/xq_c1iq7m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z5cwmjbfa"/><path class="cya2h9bxi"/><path class="gsl5knvuq"/><path class="xq_c1iq7m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bell-minus-duotone" {...props}></Icon>
