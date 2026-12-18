<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c15actb7e.css';
import '../../css/e/et1qazvhu.css';
import '../../css/k/ksjf3tivj.css';
import '../../css/d/d46bofbbg.css';
import '../../css/f/f-n35m2hz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="c15actb7e"/><rect class="et1qazvhu"/><path class="ksjf3tivj"/><circle class="d46bofbbg"/><path class="f-n35m2hz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:firefly" {...props}></Icon>
