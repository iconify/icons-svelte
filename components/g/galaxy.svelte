<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lhzu72ogj.css';
import '../../css/w/w5id_b8qp.css';
import '../../css/o/oxmzhrf0p.css';
import '../../css/o/o_bh6_bkp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lhzu72ogj"/><path class="w5id_b8qp"/><circle class="oxmzhrf0p"/><circle class="o_bh6_bkp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:galaxy" {...props}></Icon>
