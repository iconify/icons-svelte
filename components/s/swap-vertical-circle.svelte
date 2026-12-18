<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/btzci4bpl.css';
import '../../css/a/aramx9bpf.css';
import '../../css/f/fvuwe6uxn.css';
import '../../css/p/pgd1hcbaz.css';
import '../../css/h/ha_gvac0t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="btzci4bpl"/><path class="aramx9bpf"/><path class="fvuwe6uxn"/><path class="pgd1hcbaz"/><path class="ha_gvac0t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:swap-vertical-circle" {...props}></Icon>
