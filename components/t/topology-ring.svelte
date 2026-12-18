<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5g6cpb9d.css';
import '../../css/h/hvc5gcu2o.css';
import '../../css/t/tyhetpb4e.css';
import '../../css/q/qlgb82nbp.css';
import '../../css/t/tpxt-toxb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="b5g6cpb9d"/><circle class="hvc5gcu2o"/><circle class="tyhetpb4e"/><circle class="qlgb82nbp"/><path class="tpxt-toxb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:topology-ring" {...props}></Icon>
