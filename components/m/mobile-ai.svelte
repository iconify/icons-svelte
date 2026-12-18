<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/m/mmik1bpmz.css';
import '../../css/w/wdz7i7bge.css';
import '../../css/f/fq6_n3b8y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="mmik1bpmz"/><path class="wdz7i7bge"/><path class="fq6_n3b8y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mobile-ai" {...props}></Icon>
