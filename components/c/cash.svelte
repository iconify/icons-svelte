<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iuenogdrb.css';
import '../../css/c/ci_b5cbli.css';
import '../../css/h/h7wqe9wcf.css';
import '../../css/d/d31fz3s-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iuenogdrb"/><path class="ci_b5cbli"/><path class="h7wqe9wcf"/><path class="d31fz3s-p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cash" {...props}></Icon>
