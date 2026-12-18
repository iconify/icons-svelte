<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/neomnhd2j.css';
import '../../css/c/cz5j3p1ai.css';
import '../../css/y/yjagaxb7l.css';
import '../../css/s/s2aba_b7h.css';
import '../../css/b/b4ngbubxg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="neomnhd2j"/><rect class="cz5j3p1ai"/><path class="yjagaxb7l"/><circle class="s2aba_b7h"/><path class="b4ngbubxg"/><line x1="11.25" x2="11.25" y1="3" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:restroom" {...props}></Icon>
