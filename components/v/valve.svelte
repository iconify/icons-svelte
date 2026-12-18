<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lpws5cv_a.css';
import '../../css/v/vzg8zibjh.css';
import '../../css/s/s896ohbhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="lpws5cv_a"/><path class="vzg8zibjh"/><line x1="12" x2="12" y1="10.25" y2="13"/><path class="s896ohbhs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:valve" {...props}></Icon>
