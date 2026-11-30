<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/asi6h5wiw.css';
import '../../css/i/iqo45icyk.css';
import '../../css/n/ng3pptk7t.css';
import '../../css/z/zrsj1cc7l.css';
import '../../css/f/fz021w6rm.css';
import '../../css/g/g474xzbms.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="asi6h5wiw"/><path class="asi6h5wiw"/><path class="iqo45icyk"/><path class="ng3pptk7t"/><path class="zrsj1cc7l"/><path class="fz021w6rm"/><path class="g474xzbms"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:router-duotone" {...props}></Icon>
