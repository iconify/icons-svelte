<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fowo-6w1j.css';
import '../../css/e/esqyhubjy.css';
import '../../css/n/no6qbsbto.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fowo-6w1j"/><path class="esqyhubjy"/><path class="no6qbsbto"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:double-chevron-down-square" {...props}></Icon>
