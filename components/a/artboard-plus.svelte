<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/ohlbuubyj.css';
import '../../css/t/tdhp01b0h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="7.5" x2="7.5" y1="3" y2="21"/><path class="ohlbuubyj"/><line x1="3" x2="21" y1="7.5" y2="7.5"/><path class="tdhp01b0h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:artboard-plus" {...props}></Icon>
