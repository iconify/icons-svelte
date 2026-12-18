<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ejbgxxbrn.css';
import '../../css/o/o-h_zpbds.css';
import '../../css/t/t0p2-tb8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="2.75" y2="4.75"/><path class="ejbgxxbrn"/><line x1="3" x2="21" y1="17" y2="17"/><circle class="o-h_zpbds"/><path class="t0p2-tb8k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:surgery" {...props}></Icon>
