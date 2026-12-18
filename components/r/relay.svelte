<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sx86-2box.css';
import '../../css/u/umynkac1l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sx86-2box"/><line x1="3.5" x2="9" y1="16.5" y2="7.5"/><line x1="18" x2="18" y1="3" y2="8"/><path class="umynkac1l"/><line x1="11.75" x2="13.25" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:relay" {...props}></Icon>
