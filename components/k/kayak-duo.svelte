<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b9dxgs5zo.css';
import '../../css/m/mskt5_b_n.css';
import '../../css/n/n1zwqtbxm.css';
import '../../css/n/nr16gbbjq.css';
import '../../css/v/vjgmrgbqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b9dxgs5zo wm-k"/><path class="mskt5_b_n wm-k"/><path class="n1zwqtbxm wm-k"/><path class="nr16gbbjq wm-a"/><path class="vjgmrgbqg wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:kayak-duo" {...props}></Icon>
