<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/beoo24rvx.css';
import '../../css/e/e6cof8a_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="beoo24rvx"/><path class="e6cof8a_b"/><line x1="12" x2="12" y1="12" y2="21"/><line x1="8" x2="16" y1="5.25" y2="9.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:package" {...props}></Icon>
