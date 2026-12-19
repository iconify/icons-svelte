<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bzrge2b_b.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/t/tb_k7aqfg.css';
import '../../css/t/thdvuq_bc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bzrge2b_b"/><g class="n52mgrb1s"><path class="tb_k7aqfg"/><path class="thdvuq_bc"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:database-twotone" {...props}></Icon>
