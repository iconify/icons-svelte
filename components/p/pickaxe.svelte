<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/b/bupkoxb5n.css';
import '../../css/k/k-0tbm1qn.css';
import '../../css/s/szn1zqagl.css';
import '../../css/b/boq1gybhb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="bupkoxb5n"/><path class="k-0tbm1qn"/><path class="szn1zqagl"/><path class="boq1gybhb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:pickaxe" {...props}></Icon>
