<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/c/c7q_ebcea.css';
import '../../css/y/yrzdm6b0h.css';
import '../../css/e/evo_kh8wf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="c7q_ebcea"/><path class="yrzdm6b0h"/><path class="evo_kh8wf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:badge-info" {...props}></Icon>
