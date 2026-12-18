<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/far3tts6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="far3tts6b"/><line x1="12" x2="12" y1="4.5" y2="19.5"/><line x1="16" x2="16" y1="4.5" y2="19.5"/><line x1="12" x2="18" y1="4.5" y2="4.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pilcrow" {...props}></Icon>
