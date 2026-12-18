<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gv9bzpn1y.css';
import '../../css/q/qeagblzyp.css';
import '../../css/a/arxkfd95z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="gv9bzpn1y"/><circle class="qeagblzyp"/><path class="arxkfd95z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wrestling" {...props}></Icon>
