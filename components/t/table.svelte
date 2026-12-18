<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/enkhqobha.css';
import '../../css/m/mzxol-ozf.css';
import '../../css/l/lkk_5tb-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="enkhqobha"/><path class="mzxol-ozf"/><path class="lkk_5tb-m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:table" {...props}></Icon>
