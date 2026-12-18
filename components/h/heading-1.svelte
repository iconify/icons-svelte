<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lihamobay.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="3.5" y1="5" y2="19"/><line x1="11.5" x2="11.5" y1="5" y2="19"/><line x1="3.5" x2="11.5" y1="12" y2="12"/><path class="lihamobay"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:heading-1" {...props}></Icon>
