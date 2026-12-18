<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fxwnb7vgp.css';
import '../../css/b/bopi9b9jn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="17.5" y1="17.5" y2="6.5"/><circle class="fxwnb7vgp"/><circle class="bopi9b9jn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:line" {...props}></Icon>
