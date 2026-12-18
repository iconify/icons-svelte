<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ifmfo8sqo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ifmfo8sqo"/><line x1="8" x2="16" y1="7" y2="7"/><line x1="8" x2="16" y1="10.5" y2="10.5"/><line x1="8" x2="12.5" y1="14" y2="14"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chat-text" {...props}></Icon>
