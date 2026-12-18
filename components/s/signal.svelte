<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nj2ferbcr.css';
import '../../css/i/iva11tb-y.css';
import '../../css/i/i218kyb6b.css';
import '../../css/r/r8yhfabfu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nj2ferbcr"/><path class="iva11tb-y"/><path class="i218kyb6b"/><path class="r8yhfabfu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:signal" {...props}></Icon>
