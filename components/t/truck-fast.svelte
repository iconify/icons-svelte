<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b6hqk-bcy.css';
import '../../css/k/kz43o5b3y.css';
import '../../css/k/kr2dpl6qb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b6hqk-bcy"/><circle class="kz43o5b3y"/><circle class="kr2dpl6qb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:truck-fast" {...props}></Icon>
