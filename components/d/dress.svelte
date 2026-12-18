<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cfps_pb4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cfps_pb4e"/><line x1="9" x2="9" y1="3.25" y2="6.75"/><line x1="15" x2="15" y1="3.25" y2="6.75"/><line x1="9" x2="15" y1="11.5" y2="11.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dress" {...props}></Icon>
