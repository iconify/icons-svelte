<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tt3o0gwlw.css';
import '../../css/u/u3im0033e.css';
import '../../css/h/hvmeleakg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="tt3o0gwlw"/><line x1="7" x2="7" y1="4.5" y2="8"/><line x1="3.5" x2="3.5" y1="9.5" y2="14"/><circle class="u3im0033e"/><path class="hvmeleakg"/><line x1="10.5" x2="20.5" y1="6" y2="6"/><line x1="10.5" x2="20.5" y1="12" y2="12"/><line x1="10.5" x2="20.5" y1="18" y2="18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:list-letters" {...props}></Icon>
