<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xo-r_87oc.css';
import '../../css/h/hmg9b9qkg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.5" x2="4.5" y1="3" y2="21"/><path class="xo-r_87oc"/><circle class="hmg9b9qkg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:feature-flag" {...props}></Icon>
