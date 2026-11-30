<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sxb-et-gp.css';
import '../../css/g/g-kmxqb-l.css';
import '../../css/q/qsu9n_98r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sxb-et-gp"/><path class="g-kmxqb-l"/><path class="qsu9n_98r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:map-pin-minus" {...props}></Icon>
