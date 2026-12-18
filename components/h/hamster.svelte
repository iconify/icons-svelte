<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/t91yghb_m.css';
import '../../css/x/xoiy-8xji.css';
import '../../css/w/w2ova4qos.css';
import '../../css/q/qm4xxvbqu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t91yghb_m"/><path class="xoiy-8xji"/><circle class="w2ova4qos"/><path class="qm4xxvbqu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hamster" {...props}></Icon>
