<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/imjre-bst.css';
import '../../css/g/ghq1_6krx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="imjre-bst"/><line x1="14" x2="14" y1="5" y2="2.75"/><line x1="7" x2="17" y1="8" y2="8"/><rect class="ghq1_6krx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:flip-phone" {...props}></Icon>
