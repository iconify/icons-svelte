<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nvn6rlbyt.css';
import '../../css/u/uocukmozw.css';
import '../../css/p/ptg6_h1ya.css';
import '../../css/j/jlc6mib8f.css';
import '../../css/f/fztdnx8bw.css';
import '../../css/z/zxz_i0bau.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nvn6rlbyt"/><path class="uocukmozw"/><path class="ptg6_h1ya"/><path class="jlc6mib8f"/><path class="fztdnx8bw"/><path class="zxz_i0bau"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:grip-horizontal" {...props}></Icon>
