<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e5e8xu3yp.css';
import '../../css/k/k78ywd-qs.css';
import '../../css/m/mieitetne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="3" y1="5.5" y2="19.5"/><path class="e5e8xu3yp"/><circle class="k78ywd-qs"/><path class="mieitetne"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bed-search" {...props}></Icon>
