<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l3pkqlbtc.css';
import '../../css/f/f62w_dbds.css';
import '../../css/u/ui56xqgkr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l3pkqlbtc"/><path class="f62w_dbds"/><path class="ui56xqgkr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:wallet-crypto" {...props}></Icon>
