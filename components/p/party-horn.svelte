<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/llwl5tqcb.css';
import '../../css/c/cfxc03b5v.css';
import '../../css/r/ro97d7btz.css';
import '../../css/l/l5ajex2ph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="llwl5tqcb"/><circle class="cfxc03b5v"/><circle class="ro97d7btz"/><circle class="l5ajex2ph"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:party-horn" {...props}></Icon>
