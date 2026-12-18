<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/st5fz1hyq.css';
import '../../css/q/q0jc8obxd.css';
import '../../css/o/o26qfqbho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="st5fz1hyq"/><circle class="q0jc8obxd"/><circle class="o26qfqbho"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cart" {...props}></Icon>
