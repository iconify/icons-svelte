<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kaneucc_s.css';
import '../../css/v/v3dl4wbol.css';
import '../../css/x/xcja4qb9i.css';
import '../../css/q/q9be_p_mu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kaneucc_s"/><path class="v3dl4wbol"/><path class="xcja4qb9i"/><path class="q9be_p_mu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-justifycenter-twotone" {...props}></Icon>
