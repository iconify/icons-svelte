<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yo3k617mk.css';
import '../../css/f/fwe26xbsc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="10" y1="6.5" y2="6.5"/><circle class="yo3k617mk"/><line x1="15" x2="20.5" y1="6.5" y2="6.5"/><path class="fwe26xbsc"/><line x1="11.5" x2="20.5" y1="16.5" y2="16.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fine-tuning" {...props}></Icon>
