<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/t-007b-3c.css';
import '../../css/n/nuft6k_mb.css';
import '../../css/k/kbzug4q7v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t-007b-3c"/><path class="nuft6k_mb"/><path class="kbzug4q7v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:receipt" {...props}></Icon>
