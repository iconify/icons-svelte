<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/z/z0b6c2ukf.css';
import '../../css/g/gkev6-qxf.css';
import '../../css/s/srlxvmbyg.css';
import '../../css/o/o1e7g6wpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="z0b6c2ukf"/><path class="gkev6-qxf"/><path class="srlxvmbyg"/><path class="o1e7g6wpg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-bar" {...props}></Icon>
