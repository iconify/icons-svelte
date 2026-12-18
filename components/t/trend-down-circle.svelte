<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/k/kgboqa7fa.css';
import '../../css/s/szx66tb_z.css';
import '../../css/s/s0wjun01w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="kgboqa7fa"/><path class="szx66tb_z"/><path class="s0wjun01w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:trend-down-circle" {...props}></Icon>
