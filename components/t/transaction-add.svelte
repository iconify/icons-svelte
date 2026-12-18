<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vkc_kdb9m.css';
import '../../css/h/h14rmfb8m.css';
import '../../css/i/i-3jnjfcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vkc_kdb9m"/><path class="h14rmfb8m"/><path class="i-3jnjfcl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:transaction-add" {...props}></Icon>
