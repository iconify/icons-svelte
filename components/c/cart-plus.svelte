<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/st5fz1hyq.css';
import '../../css/q/q0jc8obxd.css';
import '../../css/o/o26qfqbho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="st5fz1hyq"/><circle class="q0jc8obxd"/><circle class="o26qfqbho"/><line x1="13" x2="13" y1="9.5" y2="13"/><line x1="11.25" x2="14.75" y1="11.25" y2="11.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cart-plus" {...props}></Icon>
