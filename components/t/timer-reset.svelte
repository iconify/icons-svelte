<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dqas5ce8h.css';
import '../../css/r/rmwsubc5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dqas5ce8h"/><path class="rmwsubc5r"/><line x1="10" x2="14" y1="3" y2="3"/><line x1="12" x2="12" y1="3" y2="6"/><line x1="12" x2="12" y1="13.5" y2="10"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:timer-reset" {...props}></Icon>
