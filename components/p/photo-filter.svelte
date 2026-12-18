<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/q3iyseb4z.css';
import '../../css/q/q4j34qtyt.css';
import '../../css/l/lrvazm3gp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="q3iyseb4z"/><circle class="q4j34qtyt"/><circle class="lrvazm3gp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:photo-filter" {...props}></Icon>
