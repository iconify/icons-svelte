<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hcy6nbc6c.css';
import '../../css/t/to9rd8bqg.css';
import '../../css/f/f21qdeb7h.css';
import '../../css/v/vxz7um5so.css';
import '../../css/q/qwuiuke1m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hcy6nbc6c"/><path class="to9rd8bqg"/><path class="to9rd8bqg"/><path class="f21qdeb7h"/><path class="vxz7um5so"/><path class="qwuiuke1m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clipboard-x-duotone" {...props}></Icon>
